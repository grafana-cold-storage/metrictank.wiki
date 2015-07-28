what raintank-metric does:

* create backend thread that flushes the backend queue to all backends (which is just kairosdb now)

* continuously pull out of rabbit:
   * metrics (metricDefs):
       - update/remove metric definition from in-memory cache
   * metricResults:
       - verify metric definition is in cache or add it from redis, or ES as last resort.
       - update expiry in redis
       - add metric to backend queue and ack message with rabbit.
   * grafana_events:
       - save the event to ES
