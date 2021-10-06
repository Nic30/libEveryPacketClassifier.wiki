# Overwiew of results

## Known issues

* non working implementation of EffiCuts (not present in figures)
* missing nuevomatch
* large LPM rich rulesets are actually much smaller than their nominal size (in figures real size is used, see Firewall like rules section)


## ACL like rulesets (best suited for TSS like classifiers)

* figures are for rulesets of real size 5e4 to 1e6 rules


### Classification time

![summary_cls_time_boxplot.5e4 to 1e6.png](acls/summary_cls_time_boxplot.5e4 to 1e6.png)

### Memory transfered during classification

* value for CutSplit is not and error of measurements, but the reason is currently unknown

![likwid_mem_cls.5e4 to 1e6.png](acls/likwid_mem_cls.5e4 to 1e6.png)

### Percentage of memory caused CPU stalls

![likwid_mem_stall_cls.5e4 to 1e6.png](acls/likwid_mem_stall_cls.5e4 to 1e6.png)


## Firewall like rulesets (best suited for tree based classifiers)

* figures are  for rulesets of real size 1e3 to 5e4 rules
* 1 milinon rules rulesets generated from classbench-ng do have only ~60K rules which actually can be matched
  from this reason all results are in single figure.

### Classification time

![summary_cls_time_boxplot.1e3 to 5e4.png](fws/summary_cls_time_boxplot.1e3 to 5e4.png)

### Memory transfered during classification

![likwid_mem_cls.1e3 to 5e4.png](fws/likwid_mem_cls.1e3 to 5e4.png)

### Percentage of memory caused CPU stalls

![likwid_mem_stall_cls.1e3 to 5e4.png](fws/likwid_mem_stall_cls.1e3 to 5e4.png)
