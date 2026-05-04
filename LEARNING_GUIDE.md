# Учебная документация по проекту ExpoCourse

Этот документ объясняет текущий проект простыми словами. Он рассчитан на ситуацию, когда ты только начинаешь учить React Native и хочешь понимать не только "что написать", но и "зачем это здесь".

## 1. Что это за проект

Это приложение на **React Native** через **Expo**. По смыслу оно похоже на учебный проект Sticker Smash:

1. Пользователь видит стартовую картинку.
2. Может выбрать фото из галереи.
3. После выбора фото появляются кнопки `Reset`, `Add`, `Save`.
4. Через `Add` открывается нижнее модальное окно со стикерами.
5. Выбранный стикер накладывается поверх изображения.
6. Стикер можно перетаскивать и увеличивать двойным нажатием.
7. Готовую картинку можно сохранить.

Главный экран находится в `app/(tabs)/index.tsx`.

## 2. Главные технологии

### React Native

React Native позволяет писать мобильный интерфейс на React. Вместо HTML-тегов используются компоненты React Native:

- `View` похож на `div`.
- `Text` нужен для текста.
- `Pressable` нужен для нажатий.
- `StyleSheet.create()` хранит стили.
- `FlatList` эффективно выводит списки.
- `Modal` показывает всплывающие окна.

В React Native нельзя писать обычные HTML-теги вроде `div`, `span`, `button`.

### Expo

Expo упрощает разработку React Native приложений. Он дает:

- быстрый запуск через `npm start` или `npx expo start`;
- готовые библиотеки для камеры, галереи, шрифтов, изображений;
- запуск на iOS, Android и Web;
- конфигурацию через `app.json`.

### Expo Router

Проект использует `expo-router`. Это навигация по файлам: структура папки `app` превращается в экраны приложения.

Например:

- `app/_layout.tsx` - корневой layout всего приложения;
- `app/(tabs)/_layout.tsx` - layout вкладок;
- `app/(tabs)/index.tsx` - экран `Home`;
- `app/(tabs)/about.tsx` - экран `About`;
- `app/+not-found.tsx` - экран для неизвестного маршрута.

## 3. Как устроен запуск

В `package.json` указано:

```json
"main": "expo-router/entry"
```

Это значит, что точкой входа является Expo Router. Он сам смотрит в папку `app` и собирает навигацию.

Основные команды:

```bash
npm install
npm start
npm run ios
npm run android
npm run web
npm run lint
```

Обычно для учебы достаточно:

```bash
npm start
```

После этого Expo покажет варианты запуска: iOS Simulator, Android Emulator, Expo Go или Web.

## 4. Структура проекта

```text
.
├── app/
│   ├── _layout.tsx
│   ├── +not-found.tsx
│   └── (tabs)/
│       ├── _layout.tsx
│       ├── index.tsx
│       └── about.tsx
├── components/
│   ├── Button.tsx
│   ├── CircleButton.tsx
│   ├── EmojiList.tsx
│   ├── EmojiPicker.tsx
│   ├── EmojiSticker.tsx
│   ├── IconButton.tsx
│   └── ImageViewer.tsx
├── app.json
├── package.json
├── tsconfig.json
└── README.md
```

### `app`

Папка `app` отвечает за экраны и навигацию.

### `components`

Папка `components` хранит переиспользуемые части интерфейса. Это хороший подход: экран не становится огромным, а кнопки, модальные окна и стикеры вынесены отдельно.

### `app.json`

Это конфигурация Expo-приложения: имя, иконки, splash screen, поддержка платформ и плагины.

### `tsconfig.json`

Это настройки TypeScript. Важная часть:

```json
"paths": {
  "@/*": ["./*"]
}
```

Благодаря этому можно импортировать файлы так:

```ts
import Button from '@/components/Button';
```

Вместо длинных относительных путей вроде:

```ts
import Button from '../../components/Button';
```

## 5. Навигация

### Корневой layout: `app/_layout.tsx`

Файл создает главный `Stack`:

```tsx
<Stack>
  <Stack.Screen name="(tabs)" options={{headerShown: false}} />
</Stack>
```

`Stack` - это навигация "экран поверх экрана". В этом проекте внутри него лежит группа вкладок `(tabs)`.

`headerShown: false` скрывает верхний header у stack-экрана, потому что header уже настраивается внутри вкладок.

Также здесь используется:

```tsx
<StatusBar style="light" />
```

Это делает иконки статус-бара светлыми, что подходит к темному фону приложения.

### Layout вкладок: `app/(tabs)/_layout.tsx`

Файл создает нижние вкладки:

```tsx
<Tabs>
  <Tabs.Screen name="index" />
  <Tabs.Screen name="about" />
</Tabs>
```

`name="index"` соответствует файлу `app/(tabs)/index.tsx`.

`name="about"` соответствует файлу `app/(tabs)/about.tsx`.

Иконки берутся из `@expo/vector-icons/Ionicons`.

## 6. Главный экран

Главный экран находится в `app/(tabs)/index.tsx`.

На нем собрана основная логика приложения:

- разрешение на сохранение в галерею;
- выбор изображения;
- показ кнопок;
- открытие модального окна;
- выбор emoji;
- сохранение результата;
- отдельная обработка Web и мобильных платформ.

### State: состояние экрана

В React состояние хранится через `useState`.

В этом экране есть несколько важных состояний:

```tsx
const [selectedImage, setSelectedImage] = useState<string | undefined>(undefined);
const [showAppOptions, setShowAppOptions] = useState<boolean>(false);
const [isModalVisible, setIsModalVisible] = useState<boolean>(false);
const [pickedEmoji, setPickedEmoji] = useState<ImageSourcePropType | undefined>(undefined);
```

Что они означают:

- `selectedImage` - URI выбранной пользователем картинки;
- `showAppOptions` - показывать ли кнопки `Reset`, `Add`, `Save`;
- `isModalVisible` - открыто ли модальное окно со стикерами;
- `pickedEmoji` - какой emoji-стикер выбран.

Когда вызывается `setSelectedImage(...)`, React перерисовывает экран с новым изображением.

### useEffect: запрос разрешения

```tsx
useEffect(() => {
  if (!permissionResponse?.granted) {
    requestPermission();
  }
}, []);
```

`useEffect` запускает код после первого рендера компонента. Пустой массив `[]` означает: выполнить один раз при открытии экрана.

Здесь приложение просит разрешение на доступ к медиатеке, чтобы потом сохранить изображение.

### useRef: ссылка на View

```tsx
const imageRef = useRef<View>(null);
```

`useRef` хранит ссылку на конкретный элемент интерфейса:

```tsx
<View ref={imageRef} collapsable={false}>
  <ImageViewer />
  <EmojiSticker />
</View>
```

Эта ссылка нужна, чтобы сделать "снимок" View и сохранить его как картинку.

`collapsable={false}` важно для Android: иначе React Native может оптимизировать пустой wrapper и `captureRef` не сможет его найти.

## 7. Выбор картинки

Функция `pickImageAsync` открывает галерею:

```tsx
const result = await ImagePicker.launchImageLibraryAsync({
  mediaTypes: ['images'],
  allowsEditing: true,
  quality: 1,
});
```

Если пользователь выбрал картинку:

```tsx
setSelectedImage(result.assets[0].uri);
setShowAppOptions(true);
```

`uri` - это путь к выбранному файлу. Потом он передается в `ImageViewer`.

Если пользователь отменил выбор, показывается alert.

## 8. Условный рендеринг

В React часто показывают разные части интерфейса по условию:

```tsx
{showAppOptions ? (
  <View style={styles.optionsContainer}>
    ...
  </View>
) : (
  <View style={styles.footerContainer}>
    ...
  </View>
)}
```

Если `showAppOptions === true`, показываются кнопки работы со стикером.

Если `showAppOptions === false`, показываются кнопки выбора фото.

## 9. Компоненты

### `components/Button.tsx`

Это переиспользуемая кнопка.

Она принимает props:

```ts
type Props = {
  label: string;
  theme?: 'primary';
  onPress?: () => void;
};
```

`label` - текст кнопки.

`theme` - необязательная тема. Если `theme="primary"`, кнопка выглядит иначе и показывает иконку.

`onPress` - функция, которая вызывается при нажатии.

Пример использования:

```tsx
<Button theme="primary" label="Choose a photo" onPress={pickImageAsync} />
```

### `components/ImageViewer.tsx`

Компонент показывает либо стартовую картинку, либо выбранную пользователем:

```tsx
const imageSource = selectedImage ? {uri: selectedImage} : imgSource;
```

Если `selectedImage` есть, используется выбранное фото.

Если `selectedImage` нет, используется placeholder.

### `components/IconButton.tsx`

Компонент для маленьких кнопок с иконкой и текстом: `Reset` и `Save`.

Тип:

```ts
icon: keyof typeof MaterialIcons.glyphMap;
```

означает, что в `icon` можно передать только имя иконки, которое реально есть в `MaterialIcons`.

### `components/CircleButton.tsx`

Круглая кнопка с плюсом. Она открывает модальное окно выбора стикера.

### `components/EmojiPicker.tsx`

Компонент-обертка над `Modal`.

Он принимает:

```ts
type Props = PropsWithChildren<{
  isVisible: boolean;
  onClose: () => void;
}>;
```

`PropsWithChildren` означает, что внутрь компонента можно передавать дочерние элементы:

```tsx
<EmojiPicker isVisible={isModalVisible} onClose={onModalClose}>
  <EmojiList onSelect={setPickedEmoji} onCloseModal={onModalClose} />
</EmojiPicker>
```

Внутри `EmojiPicker` эти дочерние элементы выводятся через:

```tsx
{children}
```

### `components/EmojiList.tsx`

Компонент показывает список emoji-картинок через `FlatList`.

Картинки подключаются через `require`:

```tsx
require("../assets/images/emoji1.png")
```

Когда пользователь нажимает на emoji:

```tsx
onSelect(item);
onCloseModal();
```

Сначала выбранный emoji передается наверх в `index.tsx`, потом модальное окно закрывается.

### `components/EmojiSticker.tsx`

Это самый интересный компонент. Он отвечает за:

- отображение выбранного стикера;
- перетаскивание;
- увеличение и уменьшение двойным нажатием;
- анимацию размера.

Используются две библиотеки:

- `react-native-gesture-handler` - жесты;
- `react-native-reanimated` - анимации.

Для координат используются shared values:

```tsx
const translateX = useSharedValue(0);
const translateY = useSharedValue(0);
```

При перетаскивании они меняются:

```tsx
translateX.value += event.changeX;
translateY.value += event.changeY;
```

Потом эти значения превращаются в стиль:

```tsx
transform: [
  { translateX: translateX.value },
  { translateY: translateY.value },
]
```

Для двойного нажатия используется:

```tsx
Gesture.Tap().numberOfTaps(2)
```

Если размер не увеличен, он становится в 2 раза больше. Если уже увеличен, возвращается назад.

## 10. Сохранение изображения

В `onSaveImageAsync` есть важная проверка:

```tsx
if (Platform.OS !== 'web') {
  ...
} else {
  ...
}
```

React Native может работать на разных платформах. Иногда код для мобильного приложения и Web отличается.

### На iOS и Android

Используется `captureRef`:

```tsx
const localUri = await captureRef(imageRef, {
  height: 440,
  quality: 1,
});
```

Он делает снимок View, на который указывает `imageRef`.

Потом файл сохраняется в галерею:

```tsx
await MediaLibrary.saveToLibraryAsync(localUri);
```

### На Web

Используется `dom-to-image`:

```tsx
const dataUrl = await domtoimage.toJpeg(imageRef.current, {
  quality: 0.95,
  width: 320,
  height: 440,
});
```

Затем создается временная ссылка:

```tsx
let link = document.createElement('a');
link.download = 'sticker-smash.jpeg';
link.href = dataUrl;
link.click();
```

Это запускает скачивание картинки в браузере.

## 11. TypeScript в проекте

Файлы имеют расширение `.tsx`, потому что внутри есть JSX-разметка:

```tsx
return <Text>Hello</Text>;
```

TypeScript помогает описывать props:

```ts
type Props = {
  label: string;
  onPress?: () => void;
};
```

Плюсы:

- редактор подсказывает, какие props нужны;
- легче ловить ошибки до запуска;
- проще понимать компоненты.

`strict: true` в `tsconfig.json` включает более строгие проверки.

## 12. Стили

В React Native стили похожи на CSS, но пишутся объектами:

```tsx
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#25292e',
    alignItems: 'center',
  },
});
```

Главные отличия от CSS:

- имена свойств в camelCase: `backgroundColor`, `marginHorizontal`;
- нет единиц измерения вроде `px`;
- layout строится на Flexbox;
- по умолчанию `flexDirection` равен `column`, а не `row`.

## 13. Как данные проходят через приложение

Самый важный поток данных:

1. Пользователь нажимает `Choose a photo`.
2. `pickImageAsync` получает URI картинки.
3. `setSelectedImage` сохраняет URI в state.
4. `ImageViewer` получает `selectedImage` через props.
5. `ImageViewer` показывает выбранную картинку.
6. Пользователь нажимает `Add`.
7. `setIsModalVisible(true)` открывает `EmojiPicker`.
8. Пользователь выбирает emoji в `EmojiList`.
9. `EmojiList` вызывает `onSelect(item)`.
10. В `index.tsx` вызывается `setPickedEmoji`.
11. Если `pickedEmoji` есть, рендерится `EmojiSticker`.
12. Пользователь двигает или увеличивает стикер.
13. Пользователь нажимает `Save`.
14. `captureRef` или `dom-to-image` сохраняет результат.

Это типичный React-подход: состояние хранится выше, а дочерние компоненты получают данные и функции через props.

## 14. Что стоит выучить по этому проекту

### База React

- компонент;
- props;
- state;
- условный рендеринг;
- списки;
- обработчики событий;
- хуки `useState`, `useEffect`, `useRef`.

### База React Native

- `View`, `Text`, `Pressable`, `Modal`, `FlatList`;
- `StyleSheet`;
- Flexbox;
- работа с изображениями;
- различия платформ через `Platform.OS`.

### Expo

- запуск проекта;
- `app.json`;
- Expo Router;
- `expo-image-picker`;
- `expo-media-library`;
- `expo-image`.

### Продвинутее

- `react-native-gesture-handler`;
- `react-native-reanimated`;
- сохранение UI в картинку;
- TypeScript типизация props.

## 15. Практические задания для закрепления

Попробуй делать их по одному:

1. Поменяй цвет фона приложения в `app/(tabs)/index.tsx`.
2. Измени текст кнопки `Use this photo`.
3. Добавь еще один emoji в `EmojiList.tsx`.
4. Сделай кнопку `Reset` не только скрывающей options, но и очищающей выбранный стикер.
5. Добавь третий tab, например `Settings`.
6. На экране `About` напиши описание приложения.
7. Добавь счетчик выбранных стикеров.
8. Разреши выбирать не один, а несколько стикеров.

## 16. Частые ошибки новичков

### "Почему нельзя использовать div?"

Потому что React Native не работает с DOM как обычный React для браузера. Нужно использовать `View`, `Text`, `Pressable` и другие native-компоненты.

### "Почему текст обязательно внутри Text?"

В React Native строку нельзя просто положить в `View`. Текст должен быть внутри компонента `Text`.

### "Почему стили не совсем как CSS?"

React Native использует JavaScript-объекты для стилей. Это похоже на CSS, но не одно и то же.

### "Почему нужны permissions?"

Мобильные ОС защищают личные данные пользователя. Галерея, камера, геолокация и другие возможности требуют разрешения.

### "Почему для Web отдельный код сохранения?"

На Web нет такой же медиатеки, как на телефоне. Поэтому мобильное приложение сохраняет в галерею, а браузер скачивает файл.

## 17. Как читать этот проект дальше

Рекомендуемый порядок:

1. `package.json` - понять зависимости и команды.
2. `app/_layout.tsx` - понять корневую навигацию.
3. `app/(tabs)/_layout.tsx` - понять вкладки.
4. `app/(tabs)/index.tsx` - понять главный экран и состояние.
5. `components/Button.tsx` и `components/ImageViewer.tsx` - простые компоненты.
6. `components/EmojiPicker.tsx` и `components/EmojiList.tsx` - модальное окно и список.
7. `components/EmojiSticker.tsx` - жесты и анимации.

Если что-то непонятно, лучше идти от пользовательского действия: "нажал кнопку" -> "какая функция вызвалась" -> "какой state изменился" -> "что перерисовалось".
