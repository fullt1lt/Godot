# Лекция 17. Стрельба, патроны и урон

![](./images/lesson17.png)

## Главная идея урока

На этом занятии мы добавим персонажу оружие и законченную систему боя:

- пистолет следует за курсором;
- левая кнопка мыши создаёт энергетический снаряд;
- снаряд наносит урон призраку;
- в магазине находится `6` патронов;
- клавиша `R` запускает перезарядку;
- интерфейс показывает магазин, запас и состояние перезарядки.

![Стрельба по противникам](./images/lesson17_shooting.png)

В этой лекции не нужно самостоятельно писать сложную математику наведения оружия. Готовая механика уже находится в материалах. Наша задача — понять, из каких частей состоит система и как эти части общаются друг с другом.

---

## Что мы получаем готовым

В папке с материалами находятся три PNG с прозрачным фоном:

```text
assets/
├── weapons/
│   └── energy_pistol_game.png
├── projectiles/
│   └── energy_bullet.png
└── ui/
    └── ammo_icon.png
```

### Пистолет

![Готовый игровой пистолет](./images/lesson17_energy_pistol_ready.png)

Изображение уже подготовлено в игровом размере `104 × 64`. В Godot для него можно оставить:

```text
Scale: (1, 1)
Texture Filter: Nearest
```

### Летящий снаряд

![Готовый энергетический снаряд](./images/lesson17_energy_bullet.png)

Размер PNG — `32 × 12`. Нам больше не нужно рисовать пулю через `Polygon2D`.

### Значок патрона

![Иконка энергетического патрона](./images/lesson17_ammo_icon.png)

Эта картинка используется только в интерфейсе.

> Патрон и летящий снаряд — не одно и то же. Патроны являются числами в магазине и запасе. После выстрела один патрон расходуется, а в игровом мире появляется отдельный объект `Bullet`.

---

## Как устроена механика

```text
Игрок нажимает кнопку мыши
        ↓
Player создаёт Bullet возле ствола
        ↓
Bullet летит вперёд
        ↓
Bullet касается Enemy
        ↓
Enemy получает урон
```

Отдельно работает система патронов:

```text
Магазин: 6       Запас: 24
     ↓ выстрел
Магазин: 5       Запас: 24
     ↓ клавиша R
Магазин: 6       Запас: 23
```

---

## 1. Настраиваем управление

Откройте:

```text
Project → Project Settings → Input Map
```

Добавьте два действия:

| Действие | Кнопка         |
| ---------------- | -------------------- |
| `shoot`        | Left Mouse Button    |
| `reload`       | клавиша `R` |

Имена действий должны быть написаны строчными буквами.

В коде мы будем проверять их так:

```gdscript
if Input.is_action_just_pressed("shoot"):
    shoot()

if Input.is_action_just_pressed("reload"):
    start_reload()
```

`is_action_just_pressed()` возвращает `true` только в момент нажатия кнопки.

---

## 2. Добавляем готовое оружие

Откройте `scenes/player.tscn` и добавьте узлы:

```text
Player
├── остальные узлы игрока
├── WeaponPivot (Node2D)
│   └── WeaponMirror (Node2D)
│       ├── WeaponSprite (Sprite2D)
│       └── Muzzle (Marker2D)
└── ReloadTimer (Timer)
```

Названия должны совпадать полностью.

### WeaponSprite

Перетащите в свойство `Texture` готовый файл:

```text
res://assets/weapons/energy_pistol_game.png
```

Установите:

```text
Position: (18, -6)
Scale: (1, 1)
Texture Filter: Nearest
Z Index: 2
```

### Muzzle

Установите:

```text
Position: (44, -8)
```

`Muzzle` — это невидимая точка на конце оружия. Именно в ней будут появляться новые снаряды.

У самого `WeaponPivot` установите:

```text
Position: (11, 18)
```

Теперь `WeaponPivot` находится в руке персонажа, `WeaponSprite` смещён относительно точки хвата, а `Muzzle` расположен возле конца ствола. Благодаря этому оружие вращается вокруг рукояти, а не вокруг центра изображения.

### ReloadTimer

Установите:

```text
Wait Time: 1.5
One Shot: On
```

Таймер создаёт задержку перезарядки в полторы секунды.

---

## 3. Готовая механика наведения

Ниже находится готовый код. Его можно скопировать в `scripts/player.gd`. Запоминать математические функции пока не нужно.

Он выполняет четыре действия:

1. Получает положение курсора.
2. Ограничивает угол оружия сектором `±60°`.
3. Плавно поворачивает `WeaponPivot`.
4. Зеркалит `WeaponMirror` и персонажа, когда курсор переходит на левую сторону.

Точка `WeaponPivot` находится прямо возле руки. При смене стороны она сразу переходит к другой руке, поэтому оружие не скользит через всё тело. Плавным остаётся только поворот ствола.

### Шаг 1. Копируем настройки наведения

Добавьте рядом с другими константами:

```gdscript
const MAX_AIM_ANGLE = deg_to_rad(60.0)
const AIM_SMOOTH_SPEED = 12.0
const AIM_DEAD_ZONE = 40.0
const HAND_OFFSET_X = 11.0
```

Что можно менять безопасно:

| Константа   | За что отвечает                                                                         |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| `MAX_AIM_ANGLE`    | максимальный угол подъёма и опускания ствола                  |
| `AIM_SMOOTH_SPEED` | скорость плавного поворота                                                   |
| `AIM_DEAD_ZONE`    | область возле персонажа, в которой оружие не дёргается |
| `HAND_OFFSET_X`    | небольшое смещение к правой или левой руке                       |

### Шаг 2. Получаем узлы оружия

Добавьте рядом с другими `@onready`-переменными:

```gdscript
@onready var weapon_pivot = $WeaponPivot
@onready var weapon_mirror = $WeaponPivot/WeaponMirror
@onready var muzzle = $WeaponPivot/WeaponMirror/Muzzle
@onready var reload_timer = $ReloadTimer
```

`@onready` означает: получить узел после того, как сцена полностью загрузилась.

### Шаг 3. Копируем готовую функцию

Добавьте функцию в нижнюю часть `player.gd`:

```gdscript
func update_weapon_aim(delta: float) -> void:
    var aim_direction = get_global_mouse_position() - global_position

    if aim_direction.length() < AIM_DEAD_ZONE:
        return

    var aiming_left = aim_direction.x < 0.0
    var facing_angle = PI if aiming_left else 0.0
    var relative_angle = wrapf(
        aim_direction.angle() - facing_angle,
        -PI,
        PI
    )

    relative_angle = clampf(
        relative_angle,
        -MAX_AIM_ANGLE,
        MAX_AIM_ANGLE
    )

    var smooth_weight = 1.0 - exp(-AIM_SMOOTH_SPEED * delta)
    var target_hand_x = -HAND_OFFSET_X if aiming_left else HAND_OFFSET_X

    weapon_pivot.rotation = lerp_angle(
        weapon_pivot.rotation,
        relative_angle,
        smooth_weight
    )
    weapon_pivot.position.x = target_hand_x
    weapon_mirror.transform = (
        Transform2D.FLIP_X if aiming_left else Transform2D.IDENTITY
    )

    animated_sprite.flip_h = aiming_left
```

### Шаг 4. Вызываем функцию

В существующем `_physics_process()` вызовите наведение после движения персонажа:

```gdscript
func _physics_process(delta: float) -> void:
    # Здесь остаётся код движения и анимации.

    update_weapon_aim(delta)

    if Input.is_action_just_pressed("shoot"):
        shoot()

    if Input.is_action_just_pressed("reload"):
        start_reload()
```

Не создавайте второй `_physics_process()`. Добавьте строки в уже существующую функцию.

Сложные функции `wrapf()`, `lerp_angle()` и `Transform2D.FLIP_X` пока достаточно понимать на уровне результата. Они нужны для ограничения, плавности и зеркального отражения. Подробно математику поворота мы разберём отдельно.

---

## 4. Создаём простую сцену Bullet

Создайте сцену с корневым узлом `Area2D` и назовите его `Bullet`.

Добавьте:

```text
Bullet (Area2D)
├── Sprite2D
├── CollisionShape2D
└── LifeTimer
```

Сохраните сцену:

```text
res://scenes/bullet.tscn
```

### Настраиваем Sprite2D

Перетащите в `Texture`:

```text
res://assets/projectiles/energy_bullet.png
```

Установите `Texture Filter → Nearest`.

### Настраиваем CollisionShape2D

Создайте `RectangleShape2D`:

```text
Size: (20, 6)
```

PNG отвечает за внешний вид, а `CollisionShape2D` — за попадание. Прозрачные пиксели изображения сами по себе не создают коллизию.

### Настраиваем LifeTimer

```text
Wait Time: 2.0
One Shot: On
Autostart: On
```

Если снаряд ни в кого не попал, через две секунды он удалится и не будет накапливаться в памяти.

---

## 5. Настраиваем физические слои

Откройте:

```text
Project → Project Settings → General
→ Layer Names → 2D Physics
```

Подпишите слои:

```text
Layer 1: Player
Layer 2: Enemy
Layer 3: Bullet
```

Теперь выберите корневые узлы сцен и установите:

| Объект | Collision Layer | Collision Mask                                               |
| ------------ | --------------- | ------------------------------------------------------------ |
| Player       | `1`           | оставить существующую настройку |
| Enemy        | `2`           | `0`                                                        |
| Bullet       | `3`           | только `2`                                           |

Для `Bullet (Area2D)` также проверьте:

```text
Monitoring: On
```

Это читается так: «снаряд находится на третьем слое и проверяет столкновения с объектами второго слоя».

---

## 6. Готовый скрипт снаряда

Создайте `scripts/bullet.gd` и прикрепите его к `Bullet`:

```gdscript
extends Area2D

const SPEED = 900.0
const DAMAGE = 25

var direction = Vector2.RIGHT
var has_hit = false


func setup(new_direction: Vector2) -> void:
    direction = new_direction.normalized()
    rotation = direction.angle()


func _physics_process(delta: float) -> void:
    global_position += direction * SPEED * delta


func _on_body_entered(body: Node2D) -> void:
    if has_hit:
        return

    has_hit = true

    if body.has_method("take_damage"):
        body.take_damage(DAMAGE)

    queue_free()


func _on_life_timer_timeout() -> void:
    queue_free()
```

### Что здесь происходит

```gdscript
const SPEED = 900.0
const DAMAGE = 25
```

Это две настройки снаряда: скорость и урон.

```gdscript
direction = new_direction.normalized()
```

Player передаёт направление ствола. `normalized()` делает длину направления равной единице, чтобы скорость всегда была одинаковой.

```gdscript
global_position += direction * SPEED * delta
```

Каждый кадр снаряд сдвигается вперёд. `delta` делает движение независимым от частоты кадров.

```gdscript
if body.has_method("take_damage"):
    body.take_damage(DAMAGE)
```

Если объект умеет получать урон, вызывается его функция `take_damage()`.

```gdscript
queue_free()
```

После попадания снаряд удаляется.

Подключите сигналы сцены:

```text
Bullet.body_entered → _on_body_entered
LifeTimer.timeout → _on_life_timer_timeout
```

---

## 7. Добавляем здоровье противнику

В `scripts/enemy.gd` добавьте:

```gdscript
const MAX_HEALTH = 100

var health = MAX_HEALTH

@onready var sprite = $Sprite2D
```

Теперь добавьте готовую функцию:

```gdscript
func take_damage(amount: int) -> void:
    health = max(health - amount, 0)
    print("Здоровье призрака: ", health)

    sprite.self_modulate = Color(1.0, 0.35, 0.55)
    var hit_tween = create_tween()
    hit_tween.tween_property(sprite, "self_modulate", Color.WHITE, 0.12)

    if health <= 0:
        die()


func die() -> void:
    queue_free()
```

Основная строка здесь:

```gdscript
health = max(health - amount, 0)
```

Мы вычитаем урон, но не разрешаем здоровью стать меньше нуля.

Один снаряд наносит `25` урона, а у призрака `100` здоровья:

```text
100 → 75 → 50 → 25 → 0
```

Следовательно, для уничтожения призрака требуется четыре попадания.

![Противник получает урон](./images/lesson17_enemy_damage.png)

---

## 8. Готовая механика магазина и перезарядки

Сначала Player должен знать, какую сцену создавать при выстреле:

```gdscript
const BULLET_SCENE = preload("res://scenes/bullet.tscn")
```

`preload()` заранее загружает сцену снаряда, а `instantiate()` позже создаёт её копию.

Также в `player.gd` используются три простых значения:

```gdscript
const MAGAZINE_SIZE = 6
const STARTING_RESERVE_AMMO = 24

var ammo_in_magazine = MAGAZINE_SIZE
var reserve_ammo = STARTING_RESERVE_AMMO
var is_reloading = false
```

| Переменная | Что хранит                                                                  |
| -------------------- | ------------------------------------------------------------------------------------ |
| `ammo_in_magazine` | патроны, которыми можно стрелять прямо сейчас |
| `reserve_ammo`     | оставшиеся патроны в запасе                                  |
| `is_reloading`     | идёт ли перезарядка                                                 |

### Готовая функция выстрела

```gdscript
func shoot() -> void:
    if is_reloading:
        return

    if ammo_in_magazine <= 0:
        start_reload()
        return

    var shoot_direction = weapon_mirror.global_transform.x.normalized()

    var bullet = BULLET_SCENE.instantiate()
    get_tree().current_scene.add_child(bullet)
    bullet.global_position = muzzle.global_position
    bullet.setup(shoot_direction)

    ammo_in_magazine -= 1
```

Разберём последовательность:

1. Во время перезарядки стрелять нельзя.
2. Если магазин пуст, запускается перезарядка.
3. `instantiate()` создаёт копию сцены `Bullet`.
4. Снаряд переносится в позицию `Muzzle`.
5. Снаряд получает направление ствола.
6. Из магазина вычитается один патрон.

### Готовая перезарядка

```gdscript
func start_reload() -> void:
    if is_reloading:
        return

    if ammo_in_magazine == MAGAZINE_SIZE or reserve_ammo <= 0:
        return

    is_reloading = true
    reload_timer.start()
```

Функция не запускает перезарядку повторно, не перезаряжает полный магазин и не работает при пустом запасе.

После сигнала `ReloadTimer.timeout` выполняется:

```gdscript
func _on_reload_timer_timeout() -> void:
    var missing_ammo = MAGAZINE_SIZE - ammo_in_magazine
    var loaded_ammo = min(missing_ammo, reserve_ammo)

    ammo_in_magazine += loaded_ammo
    reserve_ammo -= loaded_ammo
    is_reloading = false
```

`missing_ammo` показывает, сколько мест свободно в магазине. `min()` не позволяет загрузить больше патронов, чем осталось в запасе.

Подключите:

```text
ReloadTimer.timeout → _on_reload_timer_timeout
```

---

## 9. Добавляем интерфейс патронов и перезарядки

Это обязательная часть. Откройте `scenes/world.tscn`.

Внутри существующего `CanvasLayer` добавьте:

```text
CanvasLayer
├── EnergyBar
├── AmmoIcon (TextureRect)
├── AmmoLabel (Label)
└── ReloadLabel (Label)
```

`CanvasLayer` нужен для того, чтобы интерфейс оставался на экране и не двигался вместе с камерой.

### Шаг 1. Создаём AmmoIcon

1. Выберите `CanvasLayer`.
2. Нажмите **Add Child Node**.
3. Добавьте `TextureRect`.
4. Назовите его `AmmoIcon`.
5. Перетащите в свойство `Texture` файл:

```text
res://assets/ui/ammo_icon.png
```

Установите:

```text
Layout Mode: Position
Position X: 20
Position Y: 56
Size X: 24
Size Y: 32
Expand Mode: Ignore Size
Stretch Mode: Keep Aspect Centered
Texture Filter: Nearest
```

### Шаг 2. Создаём AmmoLabel

1. Выберите `CanvasLayer`.
2. Добавьте `Label`.
3. Назовите его `AmmoLabel`.
4. Временно напишите текст:

```text
Патроны: 6 / 24
```

Установите:

```text
Position X: 54
Position Y: 58
Size X: 226
Size Y: 32
Font Size: 24
Font Color: голубой
```

Число слева показывает магазин, число справа — запас.

### Шаг 3. Создаём ReloadLabel

1. Добавьте ещё один `Label` внутрь `CanvasLayer`.
2. Назовите его `ReloadLabel`.
3. В поле `Text` напишите:

```text
Перезарядка...
```

Установите:

```text
Position X: 20
Position Y: 92
Size X: 260
Size Y: 30
Font Size: 21
Font Color: жёлтый
Visible: Off
```

Мы выключаем `Visible`, потому что при запуске игры перезарядка ещё не идёт.

### Шаг 4. Получаем узлы в world.gd

В начале `scripts/world.gd` добавьте:

```gdscript
@onready var player = $Player
@onready var ammo_label = $CanvasLayer/AmmoLabel
@onready var reload_label = $CanvasLayer/ReloadLabel
```

### Шаг 5. Обновляем интерфейс

В существующий `_process()` добавьте:

```gdscript
func _process(_delta: float) -> void:
    energy_bar.value = player.light_energy

    ammo_label.text = "Патроны: %d / %d" % [
        player.ammo_in_magazine,
        player.reserve_ammo
    ]

    reload_label.visible = player.is_reloading
```

Что происходит:

- `%d` — место для целого числа;
- первое число берётся из магазина;
- второе число берётся из запаса;
- `ReloadLabel` виден только тогда, когда `is_reloading == true`.

Для этой первой версии интерфейса мы намеренно не используем пользовательские сигналы. `World` просто читает готовые значения Player каждый кадр. Сигналы изучим отдельно позже.

![Количество патронов и перезарядка](./images/lesson17_ammo_ui.png)

---

## 10. Проверяем игру

Запустите `world.tscn` и проверьте по порядку:

1. Пистолет следует за курсором.
2. При переходе курсора влево персонаж и оружие зеркалятся вместе.
3. Левая кнопка мыши создаёт снаряд возле `Muzzle`.
4. Снаряд летит вдоль ствола.
5. Один выстрел уменьшает магазин на единицу.
6. Снаряд попадает только в Enemy.
7. Четыре попадания уничтожают призрака.
8. Клавиша `R` включает надпись `Перезарядка...`.
9. Через `1.5` секунды магазин пополняется из запаса.
10. При пустом запасе перезарядка не запускается.
11. Старые механики движения, света и бонусов продолжают работать.
12. В Debugger нет ошибок.

---

## Практика — меняем характеристики оружия

Не создавайте новую систему. Измените только готовые константы и посмотрите на результат.

### Вариант 1. Быстрый слабый снаряд

```gdscript
const SPEED = 1200.0
const DAMAGE = 10
```

### Вариант 2. Медленный мощный снаряд

```gdscript
const SPEED = 550.0
const DAMAGE = 50
```

### Вариант 3. Большой магазин

```gdscript
const MAGAZINE_SIZE = 10
const STARTING_RESERVE_AMMO = 30
```

После каждого изменения запустите игру и объясните, что изменилось.

---

## Вопросы для проверки

1. Чем патрон отличается от летящего снаряда?
2. Почему Bullet является отдельной сценой?
3. Для чего используется `Muzzle`?
4. Что создаёт `instantiate()`?
5. Зачем движению нужен `delta`?
6. Почему PNG не заменяет `CollisionShape2D`?
7. Что означает `Collision Mask = 2` у снаряда?
8. Для чего используется `has_method("take_damage")`?
9. Почему снаряд удаляется после попадания?
10. Чем магазин отличается от запаса патронов?
11. Зачем перезарядке нужен `Timer`?
12. Что делает функция `min()` во время перезарядки?
13. Почему интерфейс находится внутри `CanvasLayer`?
14. Когда должен быть виден `ReloadLabel`?

---

## Итоги

На этой лекции мы не писали сложную систему с нуля. Мы собрали её из готовых компонентов и разобрали назначение каждого из них:

- PNG отвечает за внешний вид;
- `CollisionShape2D` отвечает за столкновение;
- `Bullet` отвечает за движение и урон;
- `Enemy` хранит здоровье;
- `Player` создаёт снаряды и хранит патроны;
- `ReloadTimer` создаёт задержку перезарядки;
- `AmmoLabel` показывает магазин и запас;
- `ReloadLabel` сообщает о перезарядке.

Главный результат: студент понимает путь от нажатия кнопки до попадания и урона, не отвлекаясь на сложную математику наведения.
