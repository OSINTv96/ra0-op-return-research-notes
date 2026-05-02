# Methodology

ra0.org reads a local Bitcoin OP_RETURN archive in read-only mode and publishes a human-oriented view of recent readable payloads.

## Readable View

The public feed and reports focus on decoded text that is likely to be useful to a human reader. Binary payloads, repeated protocol markers, lossy decodes, and other noisy rows may be excluded from the default readable surfaces.

This makes the site useful for browsing and citation, but it also means the default public view is not an exhaustive raw OP_RETURN chain export.

## Date And Search Surfaces

Search pages support keyword and exact-day OP_RETURN discovery. Exact dates are treated as UTC Bitcoin block days, from `00:00:00` inclusive through the next day exclusive.

Readable search is the default. Raw-all date search is available only where the public UI explicitly offers it.

## Report Generation

Public reports are generated from bounded archive snapshots and include their data window, generated time, indexed context, method notes, and known limits when those details are available.

The reports are intended to answer questions such as:

- What readable OP_RETURN text appeared in the sampled window?
- Which broad categories appeared?
- Which messages are worth citing as examples?
- How much of the sampled OP_RETURN activity decoded as readable plaintext?

## Limits

- The public site is not a mempool policy oracle.
- It is not a consensus rule reference.
- It is not a complete raw data mirror.
- It should not be used as the only source for forensic or financial conclusions.

For raw chain analysis, use a local Bitcoin Core node, an indexer, and reproducible queries over the full dataset.
