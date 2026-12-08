# Лекция 18. Оружие противника и здоровье игрока

![Лекция 18. Оружие противника и здоровье игрока](./images/lesson18.png)

## Главная идея урока

В лекции 17 мы добавили оружие игроку: пистолет поворачивается к курсору, создаёт пулю из точки `Muzzle`, расходует патроны и перезаряжается.

Теперь повторим знакомую механику для противника. Мы не будем создавать новые виды оружия, сложный инвентарь или систему выбора пушек. Противник получит такой же энергетический пистолет и будет автоматически стрелять в игрока по таймеру.

На занятии мы:

- добавим игроку здоровье;
- покажем здоровье в интерфейсе;
- добавим противнику знакомые узлы `WeaponPivot`, `WeaponMirror` и `Muzzle`;
- повторим логику наведения оружия;
- создадим отдельную пулю противника;
- настроим автоматическую стрельбу через `ShootTimer`;
- перезапустим сцену, когда здоровье игрока закончится.

Продолжаем проект из лекции 17.

---

## Как будет работать новая механика

```text
Игрок входит в DetectionArea противника
                  ↓
Противник начинает преследование
                  ↓
Оружие поворачивается в сторону игрока
                  ↓
ShootTimer вызывает функцию shoot()
                  ↓
Из Muzzle появляется EnemyBullet
                  ↓
Пуля касается игрока и вызывает take_damage()
                  ↓
Здоровье игрока уменьшается
```

Главное отличие от оружия игрока находится только в выборе цели:

```gdscript
# Игрок целится в курсор.
var aim_direction = get_global_mouse_position() - global_position

# Противник целится в игрока.
var aim_direction = player.global_position - global_position
```

Остальная логика будет нам уже знакома.

---

## 1. Создаём копию проекта

Скопируйте проект лекции 17 в новую папку:

```text
Practice_17/animation
        ↓
Practice_18/animation
```

Открывайте в Godot файл:

```text
Practice_18/animation/project.godot
```

Так проект предыдущего занятия останется без изменений.

---

## 2. Добавляем здоровье игроку

Откройте `scripts/player.gd`.

Сразу после `extends CharacterBody2D` объявите сигнал:

```gdscript
signal health_changed(current_health: int, max_health: int)
```

Сигнал будет сообщать интерфейсу новое значение здоровья.

Рядом с другими константами добавьте:

```gdscript
const MAX_HEALTH = 100
```

Рядом с обычными переменными добавьте:

```gdscript
var health = MAX_HEALTH
```

Теперь у игрока есть максимальное и текущее здоровье.

### Получение урона

В нижнюю часть `player.gd` добавьте:

```gdscript
func take_damage(amount: int) -> void:
    health = max(health - amount, 0)
    health_changed.emit(health, MAX_HEALTH)
    print("Здоровье игрока: ", health)

    animated_sprite.self_modulate = Color(1.0, 0.35, 0.35)
    var hit_tween = create_tween()
    hit_tween.tween_property(
        animated_sprite,
        "self_modulate",
        Color.WHITE,
        0.15
    )

    if health <= 0:
        die()
```

Строка:

```gdscript
health = max(health - amount, 0)
```

вычитает урон, но не разрешает здоровью становиться меньше нуля.

После изменения здоровья отправляем сигнал:

```gdscript
health_changed.emit(health, MAX_HEALTH)
```

Затем игрок на короткое время становится красным. Так попадание видно без дополнительных эффектов.

### Поражение игрока

Добавьте ещё одну функцию:

```gdscript
func die() -> void:
    get_tree().reload_current_scene()
```

Когда здоровье закончится, текущая сцена загрузится заново.

На этом занятии мы не добавляем жизни, чекпоинты и отдельное меню поражения. Наша задача — собрать простую и понятную систему стрельбы противника.

---

## 3. Показываем здоровье в интерфейсе

Откройте `scenes/world.tscn`.

Внутрь существующего `CanvasLayer` добавьте:

```text
CanvasLayer
├── EnergyBar
├── HealthBar
├── HealthLabel
├── AmmoIcon
├── AmmoLabel
└── ReloadLabel
```

### Настройки HealthBar

Создайте `ProgressBar` с именем `HealthBar`:

```text
Min Value: 0
Max Value: 100
Value: 100
Show Percentage: Off
Position: (20, 56)
Size: (250, 27)
```

Для заполнения полосы используйте красный `StyleBoxFlat`. Фон можно взять такой же, как у полосы энергии.

### Настройки HealthLabel

Добавьте `Label` с именем `HealthLabel`:

```text
Text: Здоровье: 100 / 100
Position: (28, 57)
Font Size: 18
```

![Полоса здоровья после попадания](./images/lesson18_health_bar.png)

На изображении здоровье уменьшилось до `80`, а энергия и количество патронов продолжают отображаться независимо.

Сдвиньте элементы патронов немного ниже, чтобы они не перекрывали здоровье.

### Получаем узлы интерфейса

Откройте `scripts/world.gd` и добавьте рядом с другими `@onready`:

```gdscript
@onready var health_bar = $CanvasLayer/HealthBar
@onready var health_label = $CanvasLayer/HealthLabel
```

Дополните функцию `_ready()`:

```gdscript
func _ready() -> void:
    reload_label.hide()
    health_bar.max_value = player.MAX_HEALTH
    health_bar.value = player.health
    update_health_ui(player.health, player.MAX_HEALTH)
    player.health_changed.connect(update_health_ui)
```

Добавьте функцию обновления интерфейса:

```gdscript
func update_health_ui(current_health: int, max_health: int) -> void:
    health_bar.value = current_health
    health_label.text = "Здоровье: %d / %d" % [
        current_health,
        max_health
    ]
```

Теперь `Player` не ищет элементы интерфейса самостоятельно. Он только отправляет сигнал, а `World` обновляет полосу и надпись.

---

## 4. Добавляем оружие противнику

Откройте `scenes/enemy.tscn`.

> Оружие игрока остаётся внутри `Player`. Для противника создаётся отдельная копия тех же узлов внутри `Enemy`.

Добавьте:

```text
Enemy
├── Sprite2D
├── CollisionShape2D
├── AnimationPlayer
├── AppearAnimationPlayer
├── DetectionArea
├── WeaponPivot (Node2D)
│   └── WeaponMirror (Node2D)
│       ├── WeaponSprite (Sprite2D)
│       └── Muzzle (Marker2D)
└── ShootTimer (Timer)
```

Названия должны полностью совпадать с кодом.

### WeaponPivot

Установите:

```text
Position: (11, 18)
```

### WeaponSprite

Для `Texture` выберите тот же пистолет, который использует игрок:

```text
res://assets/weapons/energy_pistol_game.png
```

Установите:

```text
Position: (18, -6)
Texture Filter: Nearest
Z Index: 2
```

### Muzzle

Установите:

```text
Position: (44, -8)
```

### ShootTimer

Установите:

```text
Wait Time: 1.2
One Shot: Off
Autostart: Off
```

Подключите сигнал `timeout` к корневому узлу `Enemy`. Godot создаст функцию:

```gdscript
func _on_shoot_timer_timeout() -> void:
    pass
```

Заполним её позже.

![Противник с таким же энергетическим пистолетом](./images/lesson18_enemy_weapon.png)

У игрока и противника одинаковая структура оружия. На кадре также видна вражеская пуля, летящая от `Muzzle` в сторону игрока.

---

## 5. Создаём пулю противника

У игрока уже есть сцена `scenes/bullet.tscn`. Её маска столкновений настроена на противников. Если использовать точно ту же сцену для Enemy, пуля врага не сможет определить игрока.

Создайте копию сцены и назовите её:

```text
scenes/enemy_bullet.tscn
```

Структура остаётся прежней:

```text
EnemyBullet (Area2D)
├── Sprite2D
├── CollisionShape2D
└── LifeTimer
```

Для корневого `EnemyBullet` установите:

```text
Collision Layer: 8
Collision Mask: 1
Damage: 20
```

Это означает, что вражеская пуля проверяет столкновение с первым физическим слоем, на котором находится игрок.

Чтобы визуально отличить её от выстрела игрока, можно установить для `Sprite2D` красный оттенок через `Modulate`.

### Один скрипт для двух пуль

Откройте `scripts/bullet.gd` и замените константу урона:

```gdscript
const DAMAGE = 25
```

на экспортируемую переменную:

```gdscript
@export var damage = 25
```

В обработчике столкновения замените:

```gdscript
body.take_damage(DAMAGE)
```

на:

```gdscript
body.take_damage(damage)
```

Полный обработчик выглядит так:

```gdscript
func _on_body_entered(body: Node2D) -> void:
    if has_hit:
        return

    has_hit = true

    if body.has_method("take_damage"):
        body.take_damage(damage)

    queue_free()
```

Теперь один и тот же `bullet.gd` подходит обеим сценам:

| Сцена | Цель | Урон |
| --- | --- | --- |
| `bullet.tscn` | Enemy | `25` |
| `enemy_bullet.tscn` | Player | `20` |

Мы не создаём второй почти одинаковый скрипт. Различаются только маска столкновений и значение `damage`.

---

## 6. Получаем оружие в enemy.gd

Откройте `scripts/enemy.gd`.

Рядом с другими константами добавьте:

```gdscript
const BULLET_SCENE = preload("res://scenes/enemy_bullet.tscn")
const MAX_AIM_ANGLE = deg_to_rad(60.0)
const AIM_SMOOTH_SPEED = 12.0
const HAND_OFFSET_X = 11.0
```

Получите созданные узлы:

```gdscript
@onready var weapon_pivot = $WeaponPivot
@onready var weapon_mirror = $WeaponPivot/WeaponMirror
@onready var muzzle = $WeaponPivot/WeaponMirror/Muzzle
@onready var shoot_timer = $ShootTimer
```

Выражение `$WeaponPivot` ищет узел относительно `Enemy`, потому что именно на `Enemy` находится `enemy.gd`.

Поэтому структура должна быть такой:

```text
Enemy
└── WeaponPivot
```

а не ссылаться на `WeaponPivot` игрока.

---

## 7. Повторяем наведение оружия

В лекции 17 оружие игрока смотрело в сторону мыши. У противника целью становится `player`.

Добавьте в `enemy.gd`:

```gdscript
func update_weapon_aim(delta: float) -> void:
    var aim_direction = player.global_position - global_position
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
    sprite.flip_h = aiming_left
```

В `_physics_process()` параметр `_delta` переименуйте в `delta`:

```gdscript
func _physics_process(delta: float) -> void:
```

После `move_and_slide()` вызовите:

```gdscript
update_weapon_aim(delta)
```

Мы повторили структуру функции игрока. Изменился только источник направления:

```gdscript
player.global_position - global_position
```

---

## 8. Учим противника стрелять

Добавьте в `enemy.gd` функцию:

```gdscript
func shoot() -> void:
    if not is_instance_valid(player):
        return

    var shoot_direction = muzzle.global_position.direction_to(
        player.global_position
    )
    var bullet = BULLET_SCENE.instantiate()

    get_tree().current_scene.add_child(bullet)
    bullet.global_position = muzzle.global_position
    bullet.setup(shoot_direction)
```

Порядок такой же, как у игрока:

1. Создаём экземпляр `EnemyBullet`.
2. Добавляем его в текущую сцену.
3. Переносим к точке `Muzzle`.
4. Передаём направление полёта.

### Запускаем таймер после обнаружения игрока

Дополните существующий обработчик:

```gdscript
func _on_detection_area_body_entered(body: Node2D) -> void:
    if body.is_in_group("player"):
        is_chasing = true
        shoot_timer.start()
```

До встречи с игроком таймер выключен. Когда Player попадает в `DetectionArea`, начинается преследование и запускается стрельба.

### Стреляем по сигналу timeout

Заполните обработчик таймера:

```gdscript
func _on_shoot_timer_timeout() -> void:
    if is_chasing and can_move:
        shoot()
```

Проверки нужны по двум причинам:

- `is_chasing` — противник уже обнаружил игрока;
- `can_move` — закончилась анимация появления.

Так враг не стреляет во время появления.

---

## 9. Итоговый enemy.gd

После изменений скрипт противника выглядит так:

```gdscript
extends CharacterBody2D

const SPEED = 450.0
const LOSE_DISTANCE = 600.0
const MAX_HEALTH = 100
const BULLET_SCENE = preload("res://scenes/enemy_bullet.tscn")
const MAX_AIM_ANGLE = deg_to_rad(60.0)
const AIM_SMOOTH_SPEED = 12.0
const HAND_OFFSET_X = 11.0

var is_chasing = false
var can_move = false
var health = MAX_HEALTH

@onready var player = get_tree().get_first_node_in_group("player")
@onready var sprite = $Sprite2D
@onready var weapon_pivot = $WeaponPivot
@onready var weapon_mirror = $WeaponPivot/WeaponMirror
@onready var muzzle = $WeaponPivot/WeaponMirror/Muzzle
@onready var shoot_timer = $ShootTimer


func _physics_process(delta: float) -> void:
    if not is_instance_valid(player):
        return

    if not can_move:
        return

    velocity = Vector2.ZERO

    if is_chasing:
        var distance = global_position.distance_to(player.global_position)

        if distance > LOSE_DISTANCE:
            is_chasing = false

    if is_chasing:
        var direction = global_position.direction_to(player.global_position)
        velocity = direction * SPEED

    move_and_slide()
    update_weapon_aim(delta)


func _on_detection_area_body_entered(body: Node2D) -> void:
    if body.is_in_group("player"):
        is_chasing = true
        shoot_timer.start()


func _on_appear_animation_player_animation_finished(
    anim_name: StringName
) -> void:
    if anim_name == "appear":
        can_move = true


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


func update_weapon_aim(delta: float) -> void:
    var aim_direction = player.global_position - global_position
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
    sprite.flip_h = aiming_left


func shoot() -> void:
    if not is_instance_valid(player):
        return

    var shoot_direction = muzzle.global_position.direction_to(
        player.global_position
    )
    var bullet = BULLET_SCENE.instantiate()

    get_tree().current_scene.add_child(bullet)
    bullet.global_position = muzzle.global_position
    bullet.setup(shoot_direction)


func _on_shoot_timer_timeout() -> void:
    if is_chasing and can_move:
        shoot()
```

---

## 10. Проверяем результат

![Готовая механика стрельбы противника](./images/lesson18_enemy_gameplay.png)

Запустите проект и проверьте механику по шагам:

1. Противник появляется, но не стреляет во время анимации.
2. После приближения игрока начинается преследование.
3. Пистолет противника направлен в сторону игрока.
4. `ShootTimer` создаёт пулю каждые `1.2` секунды.
5. Красная пуля появляется возле `Muzzle`.
6. Пуля летит к позиции игрока.
7. При попадании игрок коротко мигает красным.
8. Полоса здоровья уменьшается на `20`.
9. После пяти попаданий сцена запускается заново.
10. Пули игрока по-прежнему наносят противнику `25` урона.

### Если WeaponPivot равен null

`enemy.gd` установлен на `Enemy`, поэтому он ожидает такую структуру:

```text
Enemy
└── WeaponPivot
    └── WeaponMirror
        └── Muzzle
```

`player.gd` установлен на `Player` и использует другой `WeaponPivot`:

```text
Player
└── WeaponPivot
    └── WeaponMirror
        └── Muzzle
```

Одинаковые имена разрешены, потому что узлы находятся в разных сценах.

### Если пуля не наносит урон

Проверьте:

- Player находится в группе `player`;
- Player использует первый физический слой;
- у `EnemyBullet` включена маска первого слоя;
- у `Player` есть метод `take_damage()`;
- сигнал `body_entered` подключён к `_on_body_entered()`.

### Если противник не стреляет

Проверьте:

- сигнал `ShootTimer.timeout` подключён;
- `ShootTimer` находится внутри `Enemy`;
- `DetectionArea.body_entered` подключён;
- имя группы игрока написано как `player`;
- анимация `appear` устанавливает `can_move = true`.

---

## Итог урока

Мы не создавали новую сложную оружейную систему. Вместо этого повторили механику из лекции 17:

```text
WeaponPivot → WeaponMirror → Muzzle → Bullet
```

У игрока направление задаёт мышь, а у противника — позиция игрока. Один скрипт пули используется повторно, а разные маски столкновений определяют цель выстрела.

В результате:

- игрок и противник могут наносить урон друг другу;
- у игрока появилась понятная шкала здоровья;
- противник автоматически стреляет по таймеру;
- завершился базовый игровой цикл боя.
