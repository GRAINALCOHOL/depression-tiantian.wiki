# 语言：| [English](url) | > 简体中文 < |

## 什么是虚拟类？

虚拟类是用于模仿指定类的类，可以在不污染原对象状态的前提下模仿原对象的行为

## 如何使用？

以`MockMentalStatus`为例：
``` java
MentalStatus mentalStatus = MentalStatusHelper.getMentalStatus(serverPlayerEntity);
MockMentalStatus mock = new MockMentalStatus(mentalStatus);

double healAmount = mock.mentalHeal("some_reason", 5.0);
// 获取恢复量，但不会真的恢复
```

## 虚拟类分类

- MockMentalStatus
  - 语言：| [English](url) | [简体中文](url) |