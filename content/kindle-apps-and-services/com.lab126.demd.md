---
layout: default
title: com.lab126.demd
---

# com.lab126.demd

## LIPC Properties

| ID                          | Type | R/W/RW | Value                                                                                                                                                                                                     | Description |
|:---------------------------:|:----:|:------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------:|
| demAppMetricsEmissionStatus | Int  | rw     | [2]                                                                                                                                                                                                       | TODO        |
| logDemAppMetric             | Has  | rw     | [*NOT SHOWN*]                                                                                                                                                                                             | TODO        |
| demOsMetricsEmissionStatus  | Int  | rw     | [2]                                                                                                                                                                                                       | TODO        |
| logMask                     | Str  | rw     | [0x0fff0000]                                                                                                                                                                                              | TODO        |
| logDemOsMetric              | Has  | rw     | [*NOT SHOWN*]                                                                                                                                                                                             | TODO        |
| logLevel                    | Str  | rw     | [Current log level=info(Possible transient levels: all, perf, debug[9-0], info, warn, error,crit, none)(Possible persistent levels: p_all, p_perf, p_debug[0-9], p_info, p_warn,p_error, p_crit, p_none)] | TODO        |
| logDemAppEvent              | Has  | rw     | [*NOT SHOWN*]                                                                                                                                                                                             | TODO        |