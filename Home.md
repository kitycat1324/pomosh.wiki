Welcome to the pomosh wiki!
# Создание библиотеки и компонентов

Добавьте стили в файл ресурсов:Откройте res/values/themes.xml (в старых проектах styles.xml) и добавьте новые стили:

## 1. Перенос основ (Design Tokens)
Прежде чем делать кнопки, вынесите базовые значения из Figma в ресурсы библиотеки:
Цвета: В Figma найдите HEX-коды и запишите их в _ui-kit/src/main/res/values/colors.xml_ (для XML) или в Color.kt (для Compose).
Типографика: Создайте стили текста. В Figma это Text Styles. В Android это будут <style> в styles.xml с указанием textSize, fontFamily и lineHeight.
## 2. Создание кнопок (Buttons)
Не копируйте кнопку целиком, создайте базовый стиль.
В XML: Создайте _файл res/drawable/btn_background.xml (shape)_ для скруглений и заливки. Затем в styles.xml опишите:
xml
  <style name="Widget.MyApp.Button" parent="Widget.MaterialComponents.Button">
    <item name="cornerRadius">8dp</item>
    <item name="backgroundTint">@color/brand_primary</item>
    <item name="android:textAppearance">@style/TextAppearance.MyApp.Button</item>
 </style>

## 3. Текстовые компоненты
Вместо того чтобы каждый раз настраивать TextView, создайте именованные стили, соответствующие названиям в Figma (например, Headline 1, Body Regular):
В XML: Используйте атрибут android:textAppearance в макетах.
В Compose: Создайте объект Typography, где прописаны все стили из дизайна, и применяйте их: Text(text = "...", style = MaterialTheme.typography.headlineMedium).
## 4. Блоки и карточки (Containers)
Для сложных блоков (карточки товара, элементы списка) используйте MaterialCardView (XML) или Card/Surface (Compose).
Вынесите общие отступы (padding) и радиусы скругления в dimens.xml, чтобы они совпадали с сеткой в Figma (например, шаг 4dp или 8dp).

