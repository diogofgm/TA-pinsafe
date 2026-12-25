---
layout: default
title: Troubleshooting
nav_order: 7
---

# Troubleshooting

## Fields are missing

- Check that the events have the sourcetype `pinsafe`, or one it is routed to. See [Sourcetypes](sourcetypes.html).
- Check that the add-on is installed on the search heads. Field extractions run at search time.

## Timestamps or event breaks are wrong

Parsing settings apply only on the first full Splunk instance that receives the data (heavy forwarder or indexer), and only to data indexed after the add-on was installed there.
