<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-immutable-fs-trees">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# python-immutable-fs-trees

[![CI](https://github.com/hexlet-components/python-immutable-fs-trees/actions/workflows/pyci.yml/badge.svg)](https://github.com/hexlet-components/python-immutable-fs-trees/actions/workflows/pyci.yml)
[![Check](https://github.com/hexlet-components/python-immutable-fs-trees/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/python-immutable-fs-trees/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-immutable-fs-trees), образовательного проекта.

## Install

```shell
pip install hexlet-immutable-fs-trees
```

## Usage example

```python
import hexlet.fs as fs

fs.is_file(fs.mkfile("config"))  # True
fs.is_directory(fs.mkdir("etc"))  # True
tree = fs.mkdir("etc", [fs.mkfile("config"), fs.mkfile("hosts")])
children = fs.get_children(tree)
fs.get_name(children[0])  # 'config'
list(map(lambda item: fs.get_name(item), children))  # ['config', 'hosts']
```
