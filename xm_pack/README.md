# Toys Custom 3D Models — Resource Pack

- **Автор (Author):** Pizdoholic
- **Совместимость (Minecraft Java):** 26.2 (`pack_format: 88`, `min_format: [84, 0]`, `max_format: [99, 0]`)
- **Всего моделей:** 15 (вариантов в паке: 45)
- **Единый предмет с CMD:** `minecraft:bamboo_sign` (CMD 5–48)
- **Прямых замен без CMD:** 1
- **Анимированных моделей:** 1

## Установка

1. Скопируйте архив `xmas_toys_pack.zip` (или распакованную папку) в директорию `.minecraft/resourcepacks/`.
2. Откройте **Настройки → Наборы ресурсов** в Minecraft 26.2 и включите ресурспак.
3. Если ресурспак уже включён и вы обновили файлы, нажмите `F3 + T` в игре для быстрой перезагрузки.

## Структура пака

- `pack.mcmeta` — метаданные ресурспака (формат 88, диапазон `[84, 0]..[99, 0]` для совместимости с 26.2 без предупреждений).
- `pack.png` — иконка ресурспака (64×64).
- `models.yml` — реестр всех моделей с `id`, `name`, `category`, `material`, `cmd-floats` и `tags`.
- `commands.txt` — полный список команд `/give` и `summon item_display` + витринная расстановка по сетке.
- `assets/minecraft/items/*.json` — определения предметов Minecraft 1.21.4+ / 26.2 (`bamboo_sign.json` и прямые замены).
- `assets/minecraft/models/item/toys/*.json` — 3D-модели Blockbench.
- `assets/minecraft/textures/item/toys/*.png` (+ `.png.mcmeta`) — текстуры и анимационные спрайтшиты.

## Примеры выдачи предметов

```mcfunction
/minecraft:give @s minecraft:bamboo_sign[minecraft:custom_model_data={floats:[1]}]
/minecraft:give @s minecraft:breeze_rod
```

## Прямые замены ванильных предметов (без CMD)

- `minecraft:breeze_rod` → **Карамельная трость (breeze_rod)**
