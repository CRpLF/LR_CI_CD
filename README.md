# LR_CI_CD

## Ruff
https://docs.astral.sh/ruff/linter/

```bash
ruff check --config=ruff.toml .\src\
```

## Pytest
https://docs.pytest.org/en/stable/index.html

```bash
pytest
```

## Задание
1. Сделать fork репозитория
2. Ознакомиться с функционалом Ruff
3. Написать Action(s), который при создании PR в master/main:
    - Будет прогонять Unit-Тесты и отказывать в слиянии, если не пройдет хотя бы 1 тест
    - Будет выводить  ошибки Ruff (например, с помощью https://github.com/astral-sh/ruff )
