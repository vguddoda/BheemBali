# Fraud Detection with Flink

This example sketches a streaming fraud detection pipeline. It enriches transactions with account data, detects high transaction velocity, detects suspicious transaction sequences with Flink CEP, and sends deduplicated alerts to downstream systems.

> This is an API-level sketch, not a drop-in application. The domain classes, serializers, connector configuration, and function implementations are application-specific. Check connector APIs against the Flink version used by your project.

## Pipeline

1. Read transactions from Kafka and assign event timestamps and watermarks.
2. Enrich each transaction with account information, keyed by account ID.
3. Detect account-level transaction velocity in sliding event-time windows.
4. Detect a small transaction followed by a large transaction on the same card using CEP.
5. Normalize alert types, combine the alert streams, deduplicate, and write alerts to Kafka and Elasticsearch.

## Java sketch

```java
DataStream<Transaction> transactions = env
    .addSource(new FlinkKafkaConsumer<>(
        "transactions",
        new KafkaAvroDeserializationSchema<>(Transaction.class),
        kafkaProps))
    .assignTimestampsAndWatermarks(
        WatermarkStrategy.<Transaction>forBoundedOutOfOrderness(
                Duration.ofSeconds(10))
            .withTimestampAssigner((event, timestamp) -> event.getTimestamp()));

// Enrich transactions with account information.
DataStream<EnrichedTransaction> enrichedTransactions = transactions
    .keyBy(Transaction::getAccountId)
    .connect(accountInfoStream.keyBy(AccountInfo::getAccountId))
    .process(new AccountEnrichmentFunction());

// Example rule: at least 3 transactions with a total amount above $1,000
// for an account in each 30-minute window, evaluated every 5 minutes.
DataStream<VelocityAlert> velocityAlerts = enrichedTransactions
    .keyBy(EnrichedTransaction::getAccountId)
    .window(SlidingEventTimeWindows.of(Time.minutes(30), Time.minutes(5)))
    .process(new VelocityDetector(3, 1000.0));

// CEP: a small transaction followed by a large one within five minutes.
// `followedBy` allows unrelated transactions between the two matches.
Pattern<EnrichedTransaction, ?> fraudPattern = Pattern
    .<EnrichedTransaction>begin("small-tx")
    .where(tx -> tx.getAmount() < 10.0)
    .followedBy("large-tx")
    .where(tx -> tx.getAmount() > 1000.0)
    .within(Time.minutes(5));

DataStream<PatternAlert> patternAlerts = CEP.pattern(
        enrichedTransactions.keyBy(EnrichedTransaction::getCardId),
        fraudPattern)
    .select(new PatternAlertSelector());

// Both streams must have the same element type for union().
DataStream<Alert> normalizedVelocityAlerts = velocityAlerts
    .map(alert -> (Alert) alert);
DataStream<Alert> normalizedPatternAlerts = patternAlerts
    .map(alert -> (Alert) alert);

DataStream<Alert> allAlerts = normalizedVelocityAlerts
    .union(normalizedPatternAlerts)
    .keyBy(Alert::getAlertId)
    .window(TumblingEventTimeWindows.of(Time.minutes(5)))
    .aggregate(new AlertDeduplicator());

allAlerts.addSink(new FlinkKafkaProducer<>(
    "alerts", new AlertSerializer(), kafkaProps));
allAlerts.addSink(ElasticsearchSink.builder(elasticsearchConfig).build());
```

## Important behavior and implementation notes

- **CEP contiguity:** `next("large-tx")` requires the matching large transaction to be the very next event for that card. Use `followedBy("large-tx")` when intervening transactions should be ignored. Use `followedByAny` only if you want multiple possible matches from the same starting event.
- **Velocity rule:** `VelocityDetector` must count transactions and sum their amounts if the rule is “3 or more transactions totaling over $1,000.” A sliding window can emit overlapping alerts every five minutes; decide whether that is desired.
- **Alert stream types:** Java `DataStream<T>` types must agree for `union`; map both specialized alert types to a common `Alert` representation first.
- **Deduplication scope:** A five-minute tumbling window only deduplicates IDs within that window. If duplicates can arrive later, use keyed state with a defined retention period and account for late events.
- **Enrichment semantics:** `AccountEnrichmentFunction` needs a clear policy for out-of-order account updates, missing account records, and state expiry. Both connected inputs need suitable watermark behavior if downstream event-time operations depend on them.
- **Event timestamps:** `getTimestamp()` must return the unit expected by Flink's timestamp assigner (milliseconds since the epoch).
- **Connectors:** The example uses the older `FlinkKafkaConsumer` and `FlinkKafkaProducer` APIs for readability. Newer Flink versions use `KafkaSource` and `KafkaSink`; connector and Elasticsearch APIs vary by Flink and connector version.
- **Production delivery:** Two independent sinks do not form one atomic transaction. Configure checkpointing and sink delivery guarantees according to the consistency requirements of each destination.

## Imports and application-specific pieces

The sketch omits imports and implementations for `Transaction`, `AccountInfo`, `EnrichedTransaction`, alert classes, `AccountEnrichmentFunction`, `VelocityDetector`, `PatternAlertSelector`, `AlertDeduplicator`, Kafka schemas, and Elasticsearch configuration. The exact signatures depend on the selected Flink and connector versions.
