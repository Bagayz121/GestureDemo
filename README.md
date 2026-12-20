# GestureDemo

Лабораторная работа №10 «GestureDemo»: демонстрация распознавания жестов
в Jetpack Compose.

## Демонстрации

В `MainActivity.kt` собраны все примеры из лабораторной. Функция `MainScreen`
вызывает последний из них — `MultiTouchDemo`; чтобы попробовать другой пример,
достаточно заменить вызов в `MainScreen` на нужную функцию.

| Функция | Жест | Что делает |
|---|---|---|
| `ClickDemo` | нажатие | меняет цвет квадрата 100×100 dp между синим и тёмно-серым (`Modifier.clickable`) |
| `TapPressDemo` | касание, двойное касание, долгое нажатие | выводит под квадратом текст с распознанным жестом (`detectTapGestures`) |
| `DragDemo` | перетаскивание по горизонтали | двигает синий квадрат влево/вправо (`Modifier.draggable`) |
| `PointerInputDrag` | перетаскивание в любом направлении | двигает квадрат по X и Y (`detectDragGestures`) |
| `ScrollableModifier` | вертикальная прокрутка | перемещает красный квадрат (`Modifier.scrollable`) |
| `ScrollModifiers` | прокрутка по вертикали и горизонтали | показывает область 150×150 dp с изображением `vacation.jpg` 360×270 dp (`verticalScroll` + `horizontalScroll`) |
| `MultiTouchDemo` | масштабирование, поворот, перемещение | меняет размер, угол и положение синего квадрата (`Modifier.transformable` + `graphicsLayer`) |

## Как проверить

1. Собрать проект:

   ```bash
   ./gradlew assembleDebug
   ```

2. Запустить приложение на устройстве или эмуляторе.
3. Для текущего `MultiTouchDemo`: выполнить жест двумя пальцами на синем
   квадрате (в эмуляторе — с зажатым `Ctrl`), проверить масштаб, поворот и
   перемещение. В Android Studio Preview мультитач-жесты не поддерживаются.
4. Для остальных демонстраций поменять вызов в `MainScreen`, например:

   ```kotlin
   @Composable
   fun MainScreen(modifier: Modifier = Modifier) {
       TapPressDemo(modifier)
   }
   ```

5. Изображение `app/src/main/res/drawable/vacation.jpg` сгенерировано локально
   для примера прокрутки (в тексте лабораторной предлагается взять пример из
   материалов книги).
