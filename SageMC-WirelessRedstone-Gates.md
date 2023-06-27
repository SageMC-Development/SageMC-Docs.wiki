You can use gates to make your redstone creations more advanced. 
We support the following gates in this plugin:
- AND
- NAND
- NOR
- NOT
- OR
- XNOR
- XOR

## AND:
Creating the sign:
```
[wrr]
<channel>
and

```

Schematic:
| A | B | OUTPUT |
| ------------- | ------------- | ------------- |
| OFF | OFF | OFF |
| OFF | ON | OFF |
| ON | OFF | OFF |
| ON | ON | ON |

Animation:
![](https://github.com/SageMC-Development/SageMC-Docs/blob/main/GATE_AND.gif?raw=true)

## NAND:
Creating the sign:
```
[wrr]
<channel>
nand

```

Schematic:
| A | B | OUTPUT |
| ------------- | ------------- | ------------- |
| OFF | OFF | ON |
| OFF | ON | ON |
| ON | OFF | ON |
| ON | ON | OFF |

Animation:
![](https://github.com/SageMC-Development/SageMC-Docs/blob/main/GATE_NAND.gif?raw=true)

## NOR:
Creating the sign:
```
[wrr]
<channel>
nor

```

Schematic:
| A | B | OUTPUT |
| ------------- | ------------- | ------------- |
| OFF | OFF | ON |
| OFF | ON | OFF |
| ON | OFF | OFF |
| ON | ON | OFF |

Animation:
![](https://github.com/SageMC-Development/SageMC-Docs/blob/main/GATE_NOR.gif?raw=true)

## NOT:
Creating the sign:
```
[wrr]
<channel>
not

```

Schematic:
| A | OUTPUT |
| ------------- | ------------- |
| OFF | ON |
| ON | OFF |

Animation:
![](https://github.com/SageMC-Development/SageMC-Docs/blob/main/GATE_NOT.gif?raw=true)

## OR:
Creating the sign:
```
[wrr]
<channel>
or

```

Schematic:
| A | B | OUTPUT |
| ------------- | ------------- | ------------- |
| OFF | OFF | OFF |
| OFF | ON | ON |
| ON | OFF | ON |
| ON | ON | ON |

Animation:
![](https://github.com/SageMC-Development/SageMC-Docs/blob/main/GATE_OR.gif?raw=true)

## XNOR:
Creating the sign:
```
[wrr]
<channel>
xnor

```

Schematic:
| A | B | OUTPUT |
| ------------- | ------------- | ------------- |
| OFF | OFF | ON |
| OFF | ON | OFF |
| ON | OFF | OFF |
| ON | ON | ON |

Animation:
![](https://github.com/SageMC-Development/SageMC-Docs/blob/main/GATE_XNOR.gif?raw=true)

## XOR:
Creating the sign:
```
[wrr]
<channel>
xor

```

Schematic:
| A | B | OUTPUT |
| ------------- | ------------- | ------------- |
| OFF | OFF | OFF |
| OFF | ON | ON |
| ON | OFF | ON |
| ON | ON | OFF |

Animation:
![](https://github.com/SageMC-Development/SageMC-Docs/blob/main/GATE_XOR.gif?raw=true)
