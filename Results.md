## Some Results

The following table shows some of the results obtained by some of the heuristics (see the description below) in a 2 hour experiment, running on a cluster of Intel E5-2470 processor, 8 Cores, 2.3 Ghz and 32Gb or RAM memory:

| Problem Type   | Instance   | Runtime(s)    | Heuristic     | MIPGAP(%)    |
| :------------- | :----------: | -----------: | -----------: | -----------: |
|  IRPCS | Inst1_55_3_6 | 7210.238 | separated |  0.6 |
| IRPCS  | Inst1_55_3_6  | 7228.055 | function |  0.3 |
|  IRPCS | Inst1_55_3_6  | 7210.184 | pure B&C |  4.1 |
|  IRPCS | Inst2_55_3_6  | 7212.964  | separated |  0.2 |
| IRPCS  | Inst2_55_3_6  | 7242.99  | function |  0.3 |
|  IRPCS | Inst2_55_3_6  | 7210.128 | pure B&C |  0.9 |
|  IRPCS | Inst3_55_3_6   | 7210.172  | separated |  2.3 |
|  IRPCS | Inst3_55_3_6   | 7212.743    | function |  2.2 |
|  IRPCS | Inst3_55_3_6   | 7213.176  | pure B&C |  2.3 |
|  IRPCS | Inst1_70_3_12   | 7211.888    | separated |  0.9 |
|  IRPCS | Inst1_70_3_12   | 7210.86    | function |  0.8 |
|  IRPCS | Inst1_70_3_12   | 7212.682    | pure B&C | 4.3 |
|  IRPCS | Inst2_70_3_12   | 7210.369  | separated |  0.5 |
|  IRPCS | Inst2_70_3_12   | 7210.743 | function |  0.4 |
|  IRPCS | Inst2_70_3_12   | 7210.096  | pure B&C |  1.1 |
|  MVRPD | ajs4n100_l_6   | 7201.615  | separated |  2.2 |
|  MVRPD | ajs4n100_l_6   | 7200.179   | function |  4.9 |
|  MVRPD | ajs4n100_l_6   | 7201.104   | pure B&C |  11.0 |
|  MVRPD | ajs5n100_h_6   | 7200.236   | separated |  7.5 |
|  MVRPD | ajs5n100_h_6   | 7206.832    | function |  7.5 |
|  MVRPD | ajs5n100_h_6   | 7200.421   | pure B&C | 5.4 |
|  OISRC | instance_20_2_200_1   | 7200.188 | cluster | 0.2 |
|  OISRC | instance_20_2_200_1   | 7200.162 | pure B&C |0.1|
|  OISRC | instance_20_4_190_1   | 7200.251 | cluster | 0.7 |
|  OISRC | instance_20_4_190_1   | 7200.094 | pure B&C |0.7 |

Here the heuristics used were cluster (the classic VMND heuristic with __functional__ neighborhoods, the __separated__ neighborhoods (in which the parameterizations in each neighborhood were separated into new neighborhoods with that parameterization only) ) and the variable __cluster__ explained in the User's guide as well as the pure B&C)