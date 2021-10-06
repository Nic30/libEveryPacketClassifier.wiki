# Overwiew of results
* First figure is for rulesets of real size 1e3 to 5e4 rules
* Second figure is for rulesets of real size 5e4 to 1e6 rules


## Known issues

* priority and rule id for CutSplit were shifted and incorrect resulting in CutSplit classifier beeing practically empty
* some graphs seems empty but this is because the graph name is generated from nominal ruleset size and the values in graph are real ruleset size which is smaller


## ACL like rulesets (best suited for TSS like classifiers)
* First figure is for rulesets of real size 1e3 to 5e4 rules
* Second figure is for rulesets of real size 5e4 to 1e6 rules

### Classification time
![summary_cls_time_boxplot.1e3 to 5e4.png](acls/summary_cls_time_boxplot.1e3 to 5e4.png)
![summary_cls_time_boxplot.5e4 to 1e6.png](acls/summary_cls_time_boxplot.5e4 to 1e6.png)

### Memory transfered during classification
![likwid_mem_cls.1e3 to 5e4.png](acls/likwid_mem_cls.1e3 to 5e4.png)
![likwid_mem_cls.5e4 to 1e6.png](acls/likwid_mem_cls.5e4 to 1e6.png)

### Percentage of memory caused CPU stalls

![likwid_mem_stall_cls.1e3 to 5e4.png](acls/likwid_mem_stall_cls.1e3 to 5e4.png)
![likwid_mem_stall_cls.5e4 to 1e6.png](acls/likwid_mem_stall_cls.5e4 to 1e6.png)


## Firewall like rulesets (best suited for tree based classifiers)

### Classification time
![summary_cls_time_boxplot.1e3 to 5e4.png](fws/summary_cls_time_boxplot.1e3 to 5e4.png)
![summary_cls_time_boxplot.5e4 to 1e6.png](fws/summary_cls_time_boxplot.5e4 to 1e6.png)

### Memory transfered during classification
![likwid_mem_cls.1e3 to 5e4.png](fws/likwid_mem_cls.1e3 to 5e4.png)
![likwid_mem_cls.5e4 to 1e6.png](fws/likwid_mem_cls.5e4 to 1e6.png)

### Percentage of memory caused CPU stalls

![likwid_mem_stall_cls.1e3 to 5e4.png](fws/likwid_mem_stall_cls.1e3 to 5e4.png)
![likwid_mem_stall_cls.5e4 to 1e6.png](fws/likwid_mem_stall_cls.5e4 to 1e6.png)
