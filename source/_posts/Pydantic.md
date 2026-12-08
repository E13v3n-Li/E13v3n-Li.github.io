---
title: Pydantic 入门：从类型注解到数据校验与序列化
date: 2026-12-08 16:10:00
tags:
  - FastAPI
  - Pydantic
categories:
  - FastAPI
  - Pydantic
---

> 本文使用 **Pydantic v2** 的写法，通过几个简单示例，介绍它的作用、使用原因和基础用法。

# 0x01 ~ Pydantic 是什么？

Pydantic 是 Python 的一个数据校验库。我们先声明“数据应该是什么样”，Pydantic 会在接收数据时检查规则，并在允许的情况下转换类型。

举个栗子，我们希望收到的用户信息满足以下要求：

- `name` 是字符串（`str`）。
- `age` 是整数（`int`），且不能小于 0。
- 没有提供 `is_active` 时，默认使用 `True`。

其中，`is_active` 是我们自定义的字段名，表示“账号是否启用”，不是 Pydantic 的特殊关键字。`True` 表示启用，`False` 表示停用。是否允许停用账号登录，需要由业务代码决定。

这些数据要求可以集中写在一个 Pydantic 模型里。接下来，我们先看为什么只有 Python 类型注解还不够。

# 0x02 ~ 为什么有了类型注解，还需要 Pydantic？

**Python 的类型注解主要用于提示，Pydantic 则会在程序运行时实际检查数据。**

先看只使用类型注解的代码：

```python
def next_age(age: int):
    return age + 1


if __name__ == "__main__":
    print(next_age(20))
    print("-" * 20 + "分割线" + "-" * 20)
    print(next_age("20"))
```

这里的 `age: int` 是类型提示，Python 本身不会在调用时自动检查参数类型。编辑器或 mypy 等静态检查工具可以根据注解提醒我们类型不匹配，但这不等于 Python 会在运行时拒绝这些参数。

运行上面的代码，关键输出如下（省略 traceback 中的文件路径和调用位置）：

```text
21
--------------------分割线--------------------
TypeError: can only concatenate str (not "int") to str
```

**错误发生在 `age + 1` 运算时，而不是传入参数时。**

调用 `next_age("20")` 时，Python 会接收这个字符串并进入函数。随后执行 `age + 1`，相当于执行 `"20" + 1`。由于字符串不能直接与整数相加，才会抛出 `TypeError`。

如果去掉加法运算，就能更清楚地看到这一点：

```python
def show_age(age: int):
    print(age, type(age))


show_age("20")
```

输出为：

```text
20 <class 'str'>
```

虽然参数声明了 `int`，但传入的 `"20"` 仍然是字符串，程序也没有因此报错。

而外部传进来的数据经常是下面这个样子：

```python
data = {
    "name": "小明",
    "age": "20"
}
```

创建这个字典本身不会报错。此时，`data["age"]` 仍然是字符串。如果直接调用 `next_age(data["age"])`，就会在执行加法时触发前面的 `TypeError`。

我们可以自己编写类型转换、缺失字段检查和数值范围检查，也可以使用 Pydantic 统一处理这些规则。对于经常接收接口请求、外部 API 返回值或文件数据的程序，这样可以减少重复的校验代码。

# 0x03 ~ 第一个模型：声明规则，再传入数据

先安装 Pydantic v2：

```bash
python -m pip install "pydantic>=2,<3"
```

接着，通过继承 `BaseModel` 定义用户模型：

```python
from pydantic import BaseModel


class User(BaseModel):
    name: str
    age: int
    is_active: bool = True


user = User(name="小明", age="20")

print(user.name)       # 小明
print(user.age)        # 20
print(type(user.age))  # <class 'int'>
print(user.is_active)  # True
```

下面逐行解释这个模型：

| 代码                     | 含义                           |
| ------------------------ | ------------------------------ |
| `class User(BaseModel)`  | 定义一个 Pydantic 数据模型     |
| `name: str`              | 必须提供姓名，目标类型是字符串 |
| `age: int`               | 必须提供年龄，目标类型是整数   |
| `is_active: bool = True` | 可以不传，默认使用 `True`      |

运行后，控制台输出为：

```text
小明
20
<class 'int'>
True
```

可以看到，传入的 `"20"` 被转换成了整数 `20`。

Pydantic 默认允许部分类型转换，但并非任何输入都能转换成功。例如，`"20"` 可以解析成整数，`"二十"` 则无法解析。如果需要严格限制输入类型，也可以配置严格模式。

> 这里先只检查年龄的类型，`age=-1` 仍然可以通过校验。开头提到的“年龄不能小于 0”，会在 0x05 中通过 `Field` 实现。

这时，再把校验后的 `user.age` 传入 0x02 的 `next_age` 函数，就可以得到 `21`：

```python
from pydantic import BaseModel


class User(BaseModel):
    name: str
    age: int
    is_active: bool = True


def next_age(age: int):
    return age + 1


user = User(name="小明", age="20")

print(next_age(user.age))
```

输出为：

```text
21
```

这里是 Pydantic 在创建 `User` 对象时完成了校验和转换，函数参数上的类型注解本身仍然不会自动检查输入。

# 0x04 ~ 数据不合格时，会发生什么？

继续使用前面的 `User` 模型，这次传入无法解析成整数的年龄：

```python
from pydantic import BaseModel, ValidationError


class User(BaseModel):
    name: str
    age: int
    is_active: bool = True


try:
    user = User(name="小明", age="二十")
except ValidationError as e:
    print(e)
```

`"二十"` 无法解析成整数，所以 Pydantic 会抛出 `ValidationError`。错误信息会指出哪个字段出了问题，以及失败原因。

关键输出如下（省略错误信息末尾的文档链接）：

```text
1 validation error for User
age
  Input should be a valid integer, unable to parse string as an integer [type=int_parsing, input_value='二十', input_type=str]
```

缺少必填字段也会触发校验错误。例如，下面的代码没有提供 `age`：

```python
try:
    user = User(name="小明")
except ValidationError as e:
    print(e)
```

`is_active` 有默认值，可以省略；`age` 没有默认值，必须提供。

校验失败时，这次模型创建不会成功返回 `User` 对象，因此需要先处理错误，再继续使用数据。

# 0x05 ~ 使用 Field 限制数值和长度

“年龄是整数”还不够，因为 `-10` 也是整数。我们可以通过 `Field` 补充数值范围、字符串长度等规则：

```python
from pydantic import BaseModel, Field


class User(BaseModel):
    name: str = Field(min_length=2, max_length=20)
    age: int = Field(ge=0, le=150)
    is_active: bool = True


user = User(name="小明", age=20)  # 通过

# 以下每行单独执行都会校验失败：
# User(name="明", age=20)      # 姓名太短
# User(name="小明", age=-1)    # 年龄小于 0
# User(name="小明", age=200)   # 年龄大于 150
```

现在，`name` 的长度必须在 2 到 20 之间，`age` 必须在 0 到 150 之间，包含边界值。

常用的约束参数如下：

| 参数         | 含义       |
| ------------ | ---------- |
| `gt`         | 大于       |
| `ge`         | 大于或等于 |
| `lt`         | 小于       |
| `le`         | 小于或等于 |
| `min_length` | 最小长度   |
| `max_length` | 最大长度   |

注意，下面这一行虽然使用了等号，但没有设置默认值：

```python
age: int = Field(ge=0, le=150)
```

这里的 `Field` 用来声明约束，`age` 仍然是必填字段。如果希望不传时默认为 `18`，可以写成：

```python
age: int = Field(default=18, ge=0, le=150)
```

# 0x06 ~ 接收字典，导出字典或 JSON

实际使用时，外部数据经常以字典形式出现。可以通过 `model_validate()` 校验这些数据并创建模型对象：

```python
from pydantic import BaseModel


class User(BaseModel):
    name: str
    age: int
    is_active: bool = True


data = {"name": "小明", "age": "20"}

user = User.model_validate(data)

print(user.age)
print(type(user.age))

# 导出为 Python 字典
print("导出为 Python 字典")
print(user.model_dump())

# 导出为 JSON 字符串
print("导出为 JSON 字符串")
print(user.model_dump_json())
```

输出为：

```text
20
<class 'int'>
导出为 Python 字典
{'name': '小明', 'age': 20, 'is_active': True}
导出为 JSON 字符串
{"name":"小明","age":20,"is_active":true}
```

这几个方法的作用可以放在一起理解：

| 方法                        | 作用                     | 返回结果               |
| --------------------------- | ------------------------ | ---------------------- |
| `User.model_validate(data)` | 校验输入数据并创建模型   | 本例中返回 `User` 对象 |
| `user.model_dump()`         | 将模型导出为 Python 字典 | `dict`                 |
| `user.model_dump_json()`    | 将模型导出为 JSON 字符串 | `str`                  |

将模型导出为字典或 JSON，是 Pydantic 中常说的“序列化”。

还可以注意到，Python 的布尔值写作 `True` / `False`，JSON 中则写作 `true` / `false`，因此两段输出的写法有所不同。

如果接下来要把用户信息作为 JSON 发送给其他系统，就可以使用 `model_dump_json()` 得到相应的 JSON 字符串。

参考文档：

- [Pydantic 模型](https://docs.pydantic.dev/latest/concepts/models/)
- [字段与约束](https://docs.pydantic.dev/latest/concepts/fields/)
- [序列化](https://docs.pydantic.dev/latest/concepts/serialization/)
