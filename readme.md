https://docs.victoriametrics.com/victoriametrics/quick-start/

https://prometheus.io/docs/guides/go-application/

```
docker run -it --network host -v ./scrape.yaml:/etc/victoria-metrics/scrape.yaml --rm -p 8428:8428 victoriametrics/victoria-metrics:v1.156.0 --selfScrapeInterval=5s -promscrape.config=/etc/victoria-metrics/scrape.yaml
```

Check targets (scrape)
http://localhost:8428/targets

curl -Ss http://localhost:2112/metrics | grep myapp_processed_ops_total

![ripped](.markdown/ripped.png)

Dashboards [example](https://github.com/VictoriaMetrics/VictoriaMetrics/blob/master/app/vmui/packages/vmui/public/dashboards/perJobUsage.json), [doc](https://github.com/VictoriaMetrics/VictoriaMetrics/tree/master/app/vmui#predefined-dashboards), [blog](https://pub.nethence.com/monitoring/vmetrics/vmetrics-dashboard).