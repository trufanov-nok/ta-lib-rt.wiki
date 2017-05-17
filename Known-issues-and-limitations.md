## TA Indicator incorrectness in presence of NaN/Inf input values.
Current implementation doesn't contain any checks for NaN/Inf values in input data. And some TA function may return incorrect results in case they face them. For example, in TA-Lib something like moving 3-day average would be often calculated as (pseudocode):
```c
double sum = data[0] + data[1];
for (int i = 2; i < len; i++) {
    sum += data[i];
    result[i-2] = sum / 3;
    sum -= data[i-2];
}
```
And for `data[N] = [1,1,1,1,NaN,1,1, ..., 1]` the result will be:
`result[N-2] = [1,1,NaN,NaN,NaN,NaN, ..., NaN,NaN]`
instead of:
`result[N-2] = [1,1,NaN,NaN,NaN,1,..., 1,1]`

Current implementation doesn't expect `NaN`s or `Inf`s in input data so user must check correctness of input values on his own side.
The discussion of this problem is [here](https://github.com/trufanov-nok/ta-lib-rt/issues/2)