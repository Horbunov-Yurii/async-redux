Будемо робити один невеликий додаток — планувальник завдань, поступово, на базі твого конспекту:

Redux Store і базова структура.
tasksSlice.
selectors.
Підключення бекенду.
fetchTasks через createAsyncThunk.
pending / fulfilled / rejected.
Додавання задачі.
Видалення.
Зміна статусу completed.
Скорочення дублювання в extraReducers.

Конспект якраз побудований навколо такого застосунку: асинхронні операції Redux, createAsyncThunk, завантаження, додавання, видалення та оновлення завдань.

Як працюємо

Я даю тільки один маленький крок:

що робимо;
навіщо це потрібно;
код;
що має відбутися після перевірки.

==============================

npm install react-redux
npm install @reduxjs/toolkit

Крок 1. Створюємо базовий стан для задач

Поки не будемо підключати бекенд. Спочатку створимо структуру Redux, щоб зрозуміти, де будуть зберігатися наші задачі.

Створюємо файл:

src/redux/tasksSlice.js

І вставляємо:

import { createSlice } from "@reduxjs/toolkit";


const initialState = {
  items: [],
  isLoading: false,
  error: null,
};


const tasksSlice = createSlice({
  name: "tasks",
  initialState,
  reducers: {},
});


export const tasksReducer = tasksSlice.reducer;

========================
Що тут важливо зрозуміти

Наш стан має три властивості:

{
  items: [],
  isLoading: false,
  error: null,
}
items — тут будуть зберігатися всі наші задачі.
isLoading — буде показувати, чи зараз виконується запит до сервера.
error — тут буде помилка, якщо запит не виконається.


============================
Поки що просто створи цей файл. Після цього напиши «ок», і наступним маленьким кроком підключимо цей tasksReducer до store.

=======================

Крок 2. Підключаємо tasksReducer до Redux Store

Тепер ми створили tasksSlice, але Redux Store ще не знає про нього.

Знайди або створи файл:

src/redux/store.js

Встав:

import { configureStore } from "@reduxjs/toolkit";
import { tasksReducer } from "./tasksSlice";


export const store = configureStore({
  reducer: {
    tasks: tasksReducer,
  },
});
Що тут відбувається

Ось ця частина:

reducer: {
  tasks: tasksReducer,
}

означає, що в загальному Redux state з'явиться властивість tasks.

Тобто наш state буде виглядати так:

{
  tasks: {
    items: [],
    isLoading: false,
    error: null,
  },
}

Саме тому далі ми зможемо отримувати задачі через:

state.tasks.items

і це відповідає селектору з конспекту:

export const getTasks = state => state.tasks.items;

Перевірка

Поки що нічого в інтерфейсі не зміниться — це нормально.

Просто переконайся, що після запуску проєкту немає помилок.

Якщо все працює — пиши «ок», і наступним кроком створимо selectors.js та почнемо діставати дані зі Store.

===================================


Крок 3. Створюємо селектори

Тепер у нас є дані в Redux Store. Наступне питання: як компоненти будуть отримувати ці дані?

Для цього створюємо селектори.

Створи файл:

src/redux/selectors.js

І встав:

export const getTasks = state => state.tasks.items;


export const getIsLoading = state => state.tasks.isLoading;


export const getError = state => state.tasks.error;
Як це працює

Наш Redux state зараз має структуру:

{
  tasks: {
    items: [],
    isLoading: false,
    error: null,
  },
}

Тому:

Отримуємо всі задачі
export const getTasks = state => state.tasks.items;
Отримуємо стан завантаження
export const getIsLoading = state => state.tasks.isLoading;
Отримуємо помилку
export const getError = state => state.tasks.error;

Це відповідає структурі селекторів із конспекту.

Поки що ми їх ще не використовуємо в компонентах — просто створили.

Перевір, щоб проєкт запускався без помилок.

Якщо все добре — пиши «ок». Далі зробимо першу справді важливу частину: підготуємо асинхронну операцію fetchTasks через createAsyncThunk.

===========================

Крок 4. Створюємо fetchTasks

Створи файл:

src/redux/operations.js

І поки що вставимо лише імпорт і заготовку операції:

import { createAsyncThunk } from "@reduxjs/toolkit";


export const fetchTasks = createAsyncThunk(
  "tasks/fetchTasks",
  async () => {
    console.log("Починаємо отримувати задачі");
  }
);
Що тут відбувається
1. Імпортуємо createAsyncThunk
import { createAsyncThunk } from "@reduxjs/toolkit";

Ця функція допомагає створювати асинхронні операції для Redux. Саме її конспект пропонує використовувати для роботи із запитами.

2. Створюємо операцію
export const fetchTasks = createAsyncThunk(
  "tasks/fetchTasks",
  async () => {
    console.log("Починаємо отримувати задачі");
  }
);

Перший аргумент:

"tasks/fetchTasks"

— це назва нашої асинхронної операції.

Другий аргумент:

async () => {
  // тут буде асинхронний код
}

— функція, всередині якої пізніше будемо робити запит на сервер.

Важливо

Поки що ми не робимо реальний запит. Спочатку хочу, щоб ти зрозумів сам принцип:

Компонент
    ↓ dispatch(fetchTasks())
Асинхронна операція
    ↓
fetchTasks
    ↓
пізніше тут буде запит до сервера

На наступному кроці ми імпортуємо fetchTasks у App і запустимо її через:

dispatch(fetchTasks());

Тоді твій console.log реально спрацює.

Поки що встав цей код і перевір, щоб не було помилок. Потім пиши «ок».


===================================


Крок 5. Викликаємо fetchTasks після завантаження App

Відкрий:

src/components/App.jsx

або твій файл App, залежно від структури проєкту.

Додай імпорти:

import { useEffect } from "react";
import { useDispatch } from "react-redux";
import { fetchTasks } from "../redux/operations";

Шлях ../redux/operations може відрізнятися залежно від того, де саме знаходиться твій App. Якщо App знаходиться прямо в src, шлях буде ./redux/operations.

Тепер всередині компонента:

export const App = () => {
  const dispatch = useDispatch();


  useEffect(() => {
    dispatch(fetchTasks());
  }, [dispatch]);


  return (
    // твій JSX
  );
};
Що відбувається по кроках
1. Отримуємо dispatch
const dispatch = useDispatch();

Через нього ми можемо запускати Redux-операції.

2. Використовуємо useEffect
useEffect(() => {
  dispatch(fetchTasks());
}, [dispatch]);

useEffect спрацьовує після першого рендеру компонента App.

3. Запускаємо нашу операцію
dispatch(fetchTasks());

Тепер запускається:

fetchTasks

а всередині неї:

console.log("Починаємо отримувати задачі");
Перевірка

Відкрий Console у браузері. Після завантаження сторінки ти повинен побачити:

Починаємо отримувати задачі

Логіка зараз така:

App завантажився
        ↓
useEffect
        ↓
dispatch(fetchTasks())
        ↓
createAsyncThunk запускає fetchTasks
        ↓
console.log(...)

Саме такий запуск операції після монтування App показаний у конспекті.

Якщо повідомлення з'явилося в консолі — пиши «ок». Далі розберемо найважливіше: які автоматичні Redux-екшени створює createAsyncThunk (pending, fulfilled, rejected).

==============================

Зараз робимо тільки один крок

Відкрий файл:

src/main.jsx

або src/index.jsx, якщо у тебе він називається інакше.

Там, скоріш за все, зараз щось приблизно таке:

import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";


createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);

Нам потрібно додати два імпорти:

import { Provider } from "react-redux";
import { store } from "./redux/store";

І обгорнути <App /> у <Provider>:

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </StrictMode>
);

Отже, принцип буде такий:

React
  │
  ▼
Provider
  │
  │  знає про store
  ▼
App
  │
  ▼
useDispatch()
  │
  ▼
Redux Store
Чому це потрібно?

Ми в App написали:

const dispatch = useDispatch();

useDispatch() запитує:

«Де знаходиться Redux Store?»

<Provider store={store}> відповідає:

«Ось він».

Саме тому зараз React видає помилку — App знаходиться поза Provider.

Перевірка

Після зміни:

Збережи main.jsx.
Перезавантаж сторінку.
Відкрий Console.

Ми очікуємо побачити:

Починаємо отримувати задачі

і не повинно бути помилки could not find react-redux context value.

==========================

Крок 6. pending, fulfilled, rejected

Тепер настав час зрозуміти найважливішу частину createAsyncThunk.

Поки що ми маємо:

dispatch(fetchTasks());

createAsyncThunk автоматично створює для fetchTasks три екшени:

fetchTasks.pending
fetchTasks.fulfilled
fetchTasks.rejected

Вони відповідають трьом станам операції:

dispatch(fetchTasks())
        │
        ▼
     pending
   "почали запит"
        │
    ┌───┴───┐
    ▼       ▼
fulfilled  rejected
 "успіх"   "помилка"
Що це означає?

pending

Запит тільки почав виконуватися.

Ми пізніше скажемо Redux:

state.isLoading = true;

fulfilled

Запит успішно завершився.

Ми отримаємо дані від сервера і покладемо їх у:

state.items

rejected

Під час запиту виникла помилка.

Ми запишемо її в:

state.error
Зараз зробимо тільки pending

==============

Відкрий:

src/redux/tasksSlice.js

Зараз у тебе приблизно такий код:

import { createSlice } from "@reduxjs/toolkit";


const initialState = {
  items: [],
  isLoading: false,
  error: null,
};


const tasksSlice = createSlice({
  name: "tasks",
  initialState,
  reducers: {},
});


export const tasksReducer = tasksSlice.reducer;

Зміни його тільки так:

import { createSlice } from "@reduxjs/toolkit";
import { fetchTasks } from "./operations";


const initialState = {
  items: [],
  isLoading: false,
  error: null,
};


const tasksSlice = createSlice({
  name: "tasks",
  initialState,
  reducers: {},


  extraReducers: builder => {
  builder.addCase(fetchTasks.pending, state => {
    state.isLoading = true;
  });
},
});


export const tasksReducer = tasksSlice.reducer;
Що ми додали?

Ось цей імпорт:

import { fetchTasks } from "./operations";

Він потрібен, щоб tasksSlice знав про нашу асинхронну операцію.

А ось це:

extraReducers: builder => {
  builder.addCase(fetchTasks.pending, state => {
    state.isLoading = true;
  });
},

означає:

«Коли fetchTasks почав виконуватися — зміни isLoading на true».

Що відбувається тепер

Коли App виконує:

dispatch(fetchTasks());

Redux запускає:

fetchTasks.pending
        ↓
state.isLoading = true

Поки що ми не додаємо fulfilled і rejected.

Спочатку перевіримо саме цей механізм.

Збережи файл і перевір, щоб проєкт запускався без помилок.

Якщо все працює — напиши «ок».

==============================

Крок 6.2. Додаємо fulfilled

Зараз наша операція fetchTasks після запуску переходить у:

pending
   ↓
???

Тепер навчимо Redux обробляти успішне завершення операції.

Що таке fulfilled

fulfilled спрацьовує, коли асинхронна функція завершилася успішно.

У нашому випадку поки що fetchTasks нічого не повертає:

async () => {
  console.log("Починаємо отримувати задачі");
}

Але навіть без сервера вона успішно завершується.

Тому після:

fetchTasks.pending

буде:

fetchTasks.fulfilled
Додаємо fulfilled

===================

Відкрий:

src/redux/tasksSlice.js

Зараз у тебе:

extraReducers: builder => {
  builder.addCase(fetchTasks.pending, state => {
    state.isLoading = true;
  });
},

Заміни на:

extraReducers: builder => {
  builder.addCase(fetchTasks.pending, state => {
    state.isLoading = true;
  });


  builder.addCase(fetchTasks.fulfilled, state => {
    state.isLoading = false;
    state.error = null;
  });
},
Що ми зробили?

При старті:

fetchTasks.pending

виконується:

state.isLoading = true;

Тобто:

Запит почався
      ↓
isLoading = true

А після успішного завершення:

fetchTasks.fulfilled

виконується:

state.isLoading = false;
state.error = null;

Тобто:

Запит завершився
      ↓
isLoading = false
error = null
Важливий момент

Зараз ми ще не отримуємо задачі.

Тому поки що fulfilled просто говорить Redux:

«Запит успішно завершився, завантаження більше немає».

На наступному етапі ми змінимо fetchTasks, щоб він реально отримував масив задач.

Поки зроби тільки цю зміну, збережи файл і перевір, що немає помилок.


==========================

Крок 6.3. Додаємо rejected

Ми вже маємо:

pending
   ↓
запит почався

і:

fulfilled
   ↓
запит успішний

Залишився випадок, коли щось пішло не так:

rejected
   ↓
під час операції виникла помилка
Додаємо rejected

У src/redux/tasksSlice.js зараз у тебе:

extraReducers: builder => {
  builder.addCase(fetchTasks.pending, state => {
    state.isLoading = true;
  });


  builder.addCase(fetchTasks.fulfilled, state => {
    state.isLoading = false;
    state.error = null;
  });
},

Додай ще один addCase:

builder.addCase(fetchTasks.rejected, (state, action) => {
  state.isLoading = false;
  state.error = action.payload;
});

У результаті:

extraReducers: builder => {
  builder.addCase(fetchTasks.pending, state => {
    state.isLoading = true;
  });


  builder.addCase(fetchTasks.fulfilled, state => {
    state.isLoading = false;
    state.error = null;
  });


  builder.addCase(fetchTasks.rejected, (state, action) => {
    state.isLoading = false;
    state.error = action.payload;
  });
},
Що тут нового?

Зверни увагу на:

(state, action)

state — наш поточний Redux state.

action — екшен, який прийшов від createAsyncThunk.

У ньому може бути інформація про помилку.

Тому ми робимо:

state.error = action.payload;
Тепер наша схема повністю готова
dispatch(fetchTasks())
          │
          ▼
       pending
          │
     ┌────┴────┐
     ▼         ▼
 fulfilled   rejected
     │         │
     ▼         ▼
isLoading    isLoading
  false        false
              │
              ▼
           error

Поки що rejected фактично не побачимо, тому що наша fetchTasks зараз просто виконує console.log() і успішно завершується.

Наступним кроком ми вже змінимо fetchTasks, щоб він почав робити справжній HTTP-запит.

Але зараз тільки перевір цей код.


==========================

Але перш ніж підключати справжній бекенд, зробимо ще один маленький крок — подивимося, що саме приходить у fulfilled.

Крок 7. Повертаємо тестові дані з fetchTasks

Зараз наша операція:

export const fetchTasks = createAsyncThunk(
  "tasks/fetchTasks",
  async () => {
    console.log("Починаємо отримувати задачі");
  }
);

нічого не повертає.

А fulfilled може отримати результат асинхронної функції через:

action.payload

Тому зараз зробимо маленький тест без сервера.

1. Відкрий
src/redux/operations.js
2. Заміни fetchTasks

Було:

export const fetchTasks = createAsyncThunk(
  "tasks/fetchTasks",
  async () => {
    console.log("Починаємо отримувати задачі");
  }
);

Зроби:

export const fetchTasks = createAsyncThunk(
  "tasks/fetchTasks",
  async () => {
    console.log("Починаємо отримувати задачі");


    return [
      {
        id: "1",
        text: "Вивчити Redux",
        completed: false,
      },
      {
        id: "2",
        text: "Зробити домашнє завдання",
        completed: true,
      },
    ];
  }
);
Що ми зараз зробили?

Ось це:

return [
  {
    id: "1",
    text: "Вивчити Redux",
    completed: false,
  },
  {
    id: "2",
    text: "Зробити домашнє завдання",
    completed: true,
  },
];

імітує відповідь сервера.

Тобто тепер:

fetchTasks()
     ↓
повертає масив задач
     ↓
fulfilled
     ↓
action.payload

У fulfilled:

builder.addCase(fetchTasks.fulfilled, (state, action) => {
  // action.payload — це наш масив задач
});
Але поки що є одна проблема

Ми отримали задачі, але нікуди їх не записали.

Зараз fulfilled робить тільки:

state.isLoading = false;
state.error = null;

Тому state.items досі:

[]

На наступному маленькому кроці ми зробимо:

state.items = action.payload;

і побачимо, як отримані дані потрапляють у Redux Store.

Поки це не додавай. Зараз тільки зміни operations.js, збережи та перевір, що немає помилок.

========================

Крок 7.1. Записуємо отримані задачі в Redux Store

Зараз fetchTasks повертає:

[
  {
    id: "1",
    text: "Вивчити Redux",
    completed: false,
  },
  {
    id: "2",
    text: "Зробити домашнє завдання",
    completed: true,
  },
]

Ці дані потрапляють у:

action.payload

Але наш Redux Store їх поки що не зберігає.

Що потрібно змінити

Відкрий:

src/redux/tasksSlice.js

Знайди:

builder.addCase(fetchTasks.fulfilled, state => {
  state.isLoading = false;
  state.error = null;
});

Заміни на:

builder.addCase(fetchTasks.fulfilled, (state, action) => {
  state.isLoading = false;
  state.error = null;
  state.items = action.payload;
});
Що тут відбулося?

Раніше ми просто говорили:

state.isLoading = false;

Тобто:

«Завантаження закінчилось».

Тепер додали:

state.items = action.payload;

Тобто:

«Візьми дані, які повернув fetchTasks, і поклади їх у items».

Подивимося на весь процес
App
 │
 │ dispatch(fetchTasks())
 ▼
createAsyncThunk
 │
 │ повертає масив задач
 ▼
fetchTasks.fulfilled
 │
 │ action.payload
 ▼
tasksSlice
 │
 │ state.items = action.payload
 ▼
Redux Store

І наш state тепер стане:

{
  tasks: {
    items: [
      {
        id: "1",
        text: "Вивчити Redux",
        completed: false
      },
      {
        id: "2",
        text: "Зробити домашнє завдання",
        completed: true
      }
    ],
    isLoading: false,
    error: null
  }
}
Важливий момент

Поки що ти не побачиш задачі на сторінці, тому що App у нас поки повертає:

<>
</>

Ми зараз перевіряємо саме роботу Redux, а не інтерфейс.

Зроби тільки цю зміну, збережи файл і перевір, що помилок немає.

======================


Крок 7.2. Перевіряємо state.items

Ми вже створили селектор:

export const getTasks = state => state.tasks.items;

Тепер використаємо його в App.

Відкрий:

src/App.jsx

Зараз у тебе є:

import { useEffect } from "react";
import { useDispatch } from "react-redux";
import { fetchTasks } from "./redux/operations";

Зміни імпорт react-redux:

import { useDispatch, useSelector } from "react-redux";

І додай імпорт селектора:

import { getTasks } from "./redux/selectors";

Тепер всередині App після dispatch додай:

const tasks = useSelector(getTasks);

Отримаємо:

function App() {
  const dispatch = useDispatch();
  const tasks = useSelector(getTasks);


  useEffect(() => {
    dispatch(fetchTasks());
  }, [dispatch]);


  console.log(tasks);


  return (
    <>
    </>
  );
}
Що робить useSelector?

Ось це:

const tasks = useSelector(getTasks);

означає:

«Візьми з Redux Store задачі за допомогою селектора getTasks».

Наш селектор:

export const getTasks = state => state.tasks.items;

тому:

Redux Store
    ↓
state.tasks.items
    ↓
getTasks
    ↓
tasks
Що має бути в Console?

Після запуску ти повинен побачити масив:

[
  {
    id: "1",
    text: "Вивчити Redux",
    completed: false
  },
  {
    id: "2",
    text: "Зробити домашнє завдання",
    completed: true
  }
]

Це дуже важливий момент: ми щойно пройшли шлях від createAsyncThunk до компонента React.

Поки що нічого більше не робимо.

===========================

Крок 8. Підключаємо MockAPI

До цього моменту ми використовували тестові дані:

return [
  {
    id: "1",
    text: "Вивчити Redux",
    completed: false,
  },
  {
    id: "2",
    text: "Зробити домашнє завдання",
    completed: true,
  },
];

Це була імітація відповіді сервера.

Тепер хочемо отримувати задачі справжнім HTTP-запитом.

Схема стане такою:

React
  ↓
dispatch(fetchTasks())
  ↓
createAsyncThunk
  ↓
axios.get(...)
  ↓
MockAPI
  ↓
масив задач
  ↓
fulfilled
  ↓
Redux Store

=====================

Крок 8.1. Встановлюємо Axios

Для HTTP-запитів використаємо axios.

У терміналі виконай:

npm install axios

Після встановлення перевір, що проєкт запускається без помилок.

Поки не створюємо API і не змінюємо operations.js.

=============================

Крок 10. Створюємо бекенд у MockAPI

До цього ми використовували тестові дані прямо в коді:

return [
  {
    id: "1",
    text: "Вивчити Redux",
    completed: false,
  },
];

Тепер ці дані повинні зберігатися не в React, а на сервері.

Для цього використаємо MockAPI.

1. Відкрий MockAPI

Перейди на:

mockapi.io

Створи проєкт.

Після створення тобі буде доступний URL приблизно такого вигляду:

https://xxxxxxxx.mockapi.io
2. Створюємо ресурс tasks

У своєму проєкті MockAPI знайди створення Resource.

Назви ресурс:

tasks

Тобто нам потрібен endpoint:

/tasks

У результаті URL буде приблизно:

https://xxxxxxxx.mockapi.io/tasks
3. Створюємо тестові задачі

Додай у tasks кілька об'єктів.

Наприклад:

Task: Вивчити Redux
Completed: false

і:

Task: Зробити домашнє завдання
Completed: true

Тут важливо звернути увагу:

id створювати вручну не потрібно.

MockAPI сам створить унікальний id.

Отже, приблизно сервер зберігатиме:

[
  {
    id: "1",
    text: "Вивчити Redux",
    completed: false
  },
  {
    id: "2",
    text: "Зробити домашнє завдання",
    completed: true
  }
]

Але реальні id у тебе будуть іншими.

Чому ми це робимо?

Тепер у нас буде справжній CRUD:

Create  → додати задачу
Read    → отримати задачі
Update  → змінити completed
Delete  → видалити задачу

Саме це і є основна практична частина сьогоднішнього уроку.

Поки що код НЕ змінюємо

Твоє завдання зараз тільки:

Відкрити MockAPI.
Створити проєкт.
Створити ресурс tasks.
Додати 2–3 тестові задачі.
Переконатися, що endpoint /tasks повертає масив задач.

Коли створиш — не переходь далі самостійно.  наступним маленьким кроком підключимо цей URL до axios.

======================


Крок 11. Підключаємо Axios до fetchTasks

Зараз у operations.js у нас ще тестові дані:

return [
  {
    id: "1",
    text: "Вивчити Redux",
    completed: false,
  },
  ...
];

Їх більше не потрібно.

1. Відкрий
src/redux/operations.js
2. Додай імпорт Axios

На початку файлу:

import axios from "axios";

Отримаємо:

import { createAsyncThunk } from "@reduxjs/toolkit";
import axios from "axios";
3. Поки що змінюємо тільки fetchTasks

Заміни його на:

export const fetchTasks = createAsyncThunk(
  "tasks/fetchTasks",
  async () => {
    const response = await axios.get(
      "https://64f9c6874098a7f2fc14f7c7.mockapi.io/tasks"
    );


    return response.data;
  }
);
Що тут відбувається?

Ось цей рядок:

const response = await axios.get("...");

відправляє:

GET
 ↓
https://...mockapi.io/tasks

Сервер повертає JSON.

Axios кладе отримані дані в:

response.data

Тому:

return response.data;

передає масив задач у createAsyncThunk.

Далі він потрапить сюди:

fetchTasks.fulfilled

а там ми вже маємо:

state.items = action.payload;

Отримуємо повний ланцюжок:

App
 ↓
dispatch(fetchTasks())
 ↓
createAsyncThunk
 ↓
axios.get()
 ↓
MockAPI
 ↓
response.data
 ↓
fulfilled
 ↓
action.payload
 ↓
state.items
Що зараз перевіряємо

Після збереження сторінка повинна завантажитися без помилок.

А в Console наш старий:

Починаємо отримувати задачі

вже не з'явиться, бо ми його прибрали.

Поки нічого більше не змінюй.

============================

Крок 12. Виводимо задачі на сторінку

Поки що App.jsx приблизно такий:

const tasks = useSelector(getTasks);


useEffect(() => {
  dispatch(fetchTasks());
}, [dispatch]);


console.log(tasks);

Зараз замість console.log() зробимо простий список.

Зміни тільки return

Було:

return (
  <>
  </>
);

Зроби:

return (
  <>
    <h1>Планувальник завдань</h1>


    <ul>
      {tasks.map(task => (
        <li key={task.text}>
          {task.text}
        </li>
      ))}
    </ul>
  </>
);
Що тут відбувається?

У нас є:

const tasks = useSelector(getTasks);

tasks містить дані з Redux:

[
  {
    id: "...",
    text: "Вивчити Redux",
    completed: false
  },
  ...
]

Потім:

tasks.map(...)

проходить по кожній задачі.

Для кожної створюється:

<li>
  {task.text}
</li>

А:

key={task.id}

дає React унікальний ключ для кожного елемента списку.

На сторінці має з'явитися:
Планувальник завдань


• Вивчити Redux
• Зробити домашнє завдання
• Повторити createAsyncThunk

🎯 Це важливий результат: дані пройшли весь шлях:

MockAPI
   ↓
Axios
   ↓
createAsyncThunk
   ↓
fulfilled
   ↓
Redux Store
   ↓
useSelector
   ↓
React
   ↓
екран

Поки що не додаємо форму, видалення чи checkbox.

Зроби тільки цей крок і перевір сторінку.


=======================


Крок 13. Створюємо addTask

Поки що ми маємо тільки:

GET /tasks

тобто отримання задач.

Тепер навчимо Redux виконувати:

POST /tasks

тобто додавати нову задачу на сервер.

13.1. Додаємо addTask

Відкрий:

src/redux/operations.js

У тебе зараз є fetchTasks.

Після нього додай:

export const addTask = createAsyncThunk(
  "tasks/addTask",
  async text => {
    const response = await axios.post(
      "https://64f9c6874098a7f2fc14f7c7.mockapi.io/tasks",
      {
        text,
        completed: false,
      }
    );


    return response.data;
  }
);

Тепер файл приблизно такий:

import { createAsyncThunk } from "@reduxjs/toolkit";
import axios from "axios";


export const fetchTasks = createAsyncThunk(
  "tasks/fetchTasks",
  async () => {
    const response = await axios.get(
      "https://64f9c6874098a7f2fc14f7c7.mockapi.io/tasks"
    );


    return response.data;
  }
);


export const addTask = createAsyncThunk(
  "tasks/addTask",
  async text => {
    const response = await axios.post(
      "https://64f9c6874098a7f2fc14f7c7.mockapi.io/tasks",
      {
        text,
        completed: false,
      }
    );


    return response.data;
  }
);
Що ми щойно створили?

Операцію:

addTask

Вона очікує текст задачі:

dispatch(addTask("Вивчити React"));

Потім:

axios.post(...)

відправляє на сервер:

{
  text: "Вивчити React",
  completed: false
}

А сервер повинен повернути створену задачу.

Тобто:

dispatch(addTask("Вивчити React"))
             ↓
        createAsyncThunk
             ↓
         axios.post()
             ↓
        MockAPI /tasks
             ↓
      створена задача
             ↓
       response.data
Але поки що важливо:

Ми тільки створили операцію.

Вона ще ніде не викликається.

Тому після збереження на сторінці нічого нового не повинно відбутися — це нормально.

Перевір, що помилок немає.

==============================

Крок 13.2. Обробляємо addTask.fulfilled

Зараз після:

axios.post(...)

сервер повертає нову задачу:

{
  text: "Вивчити React",
  completed: false,
  id: "..."
}

Але нам потрібно додати цю задачу в:

state.items

Саме це буде робити addTask.fulfilled.

Відкрий
src/redux/tasksSlice.js

Зараз у тебе вже є extraReducers для fetchTasks.

Знайди приблизно таку частину:

extraReducers: builder => {
  builder
    .addCase(fetchTasks.fulfilled, (state, action) => {
      state.items = action.payload;
    });
}

Поки нічого не видаляй.

Додай після fetchTasks.fulfilled ще один .addCase():

.addCase(addTask.fulfilled, (state, action) => {
  state.items.push(action.payload);
});
Не забудь імпорт

На початку tasksSlice.js у тебе зараз, скоріш за все:

import { createSlice } from "@reduxjs/toolkit";
import { fetchTasks } from "./operations";

Зміни на:

import { createSlice } from "@reduxjs/toolkit";
import { fetchTasks, addTask } from "./operations";
Що тепер відбувається?

Маємо ланцюжок:

addTask()
   ↓
axios.post()
   ↓
MockAPI
   ↓
нова задача
   ↓
addTask.fulfilled
   ↓
action.payload
   ↓
state.items.push(action.payload)

Ось цей рядок:

state.items.push(action.payload);

означає:

«Візьми задачу, яку повернув сервер, і додай її до масиву задач у Redux».

Але поки що є одна важлива річ

Ми ще не запускаємо addTask з інтерфейсу.

Тобто кнопку/форму будемо робити на наступному маленькому кроці.

Зараз наше завдання тільки перевірити, що tasksSlice.js компілюється без помилок.

=========================

Крок 13.3. Створюємо форму додавання задачі

Поки не будемо створювати окремий компонент. Зробимо максимально просто — прямо в App.jsx, щоб спочатку зрозуміти логіку.

1. Відкрий App.jsx

У тебе вже є:

import { useEffect } from "react";
import { useDispatch, useSelector } from "react-redux";

Перевір, що useSelector також імпортований.

Також додай addTask:

import { fetchTasks, addTask } from "./redux/operations";
2. Додай функцію handleSubmit

Всередині App:

const handleSubmit = event => {
  event.preventDefault();


  const text = event.target.elements.text.value;


  dispatch(addTask(text));


  event.target.reset();
};
Що тут відбувається?

Коли користувач натискає кнопку:

Submit
   ↓
handleSubmit
   ↓
беремо текст
   ↓
dispatch(addTask(text))
   ↓
POST /tasks
3. Додай форму в return

Перед <ul>:

<form onSubmit={handleSubmit}>
  <input
    type="text"
    name="text"
    placeholder="Введіть задачу"
  />


  <button type="submit">
    Додати
  </button>
</form>

У результаті приблизно:

return (
  <>
    <h1>Планувальник завдань</h1>


    <form onSubmit={handleSubmit}>
      <input
        type="text"
        name="text"
        placeholder="Введіть задачу"
      />


      <button type="submit">
        Додати
      </button>
    </form>


    <ul>
      {tasks.map(task => (
        <li key={task.text}>
          {task.text}
        </li>
      ))}
    </ul>
  </>
);
Що повинно статися

Вводиш:

Вивчити React

натискаєш:

Додати

і відбувається:

форма
 ↓
handleSubmit
 ↓
dispatch(addTask("Вивчити React"))
 ↓
axios.post()
 ↓
MockAPI
 ↓
addTask.fulfilled
 ↓
state.items.push()
 ↓
Redux оновлює App
 ↓
нова задача з'являється у списку

🎯 Це вже повний Create у нашому CRUD.

Зараз не додаємо pending, rejected, валідацію чи очищення поля окремо — зробимо це пізніше.

Перевір:

Введи нову задачу.
Натисни Додати.
Подивись, чи з'явилася вона у списку.
За бажанням онови сторінку — задача повинна залишитися, бо вона зберігається на MockAPI.

======================

Крок 14. Створюємо deleteTask

Поки що ми створили addTask, але операції видалення ще немає.

14.1. Додаємо операцію

Відкрий:

src/redux/operations.js

Після addTask додай:

export const deleteTask = createAsyncThunk(
  "tasks/deleteTask",
  async taskId => {
    const response = await axios.delete(
      `https://64f9c6874098a7f2fc14f7c7.mockapi.io/tasks/${taskId}`
    );


    return response.data;
  }
);
Що тут відбувається?

Ми створили:

deleteTask

яка очікує:

taskId

Наприклад:

dispatch(deleteTask("2"));

Після цього Axios виконає:

DELETE /tasks/2

Тобто сервер видалить задачу з id = "2".

Що повертає сервер?

Після:

await axios.delete(...)

результат знаходиться в:

response.data

Тому ми повертаємо:

return response.data;

Це буде використовуватися в:

deleteTask.fulfilled

на наступному кроці.

Але поки що ми її не запускаємо

Зараз ми лише створили операцію:

deleteTask
     ↓
axios.delete()
     ↓
DELETE /tasks/:id

Поки не додаємо кнопку Delete і не змінюємо tasksSlice.

Збережи файл і перевір, щоб не було помилок.

=========================

Крок 14.2. Обробляємо deleteTask.fulfilled

Зараз відбувається така ситуація:

React
 ↓
dispatch(deleteTask(id))
 ↓
DELETE /tasks/id
 ↓
MockAPI видаляє задачу

Але Redux поки не знає, що задачу потрібно прибрати з:

state.items

Тому після видалення вона поки може залишатися на екрані.

1. Імпортуємо deleteTask

У tasksSlice.js зараз:

import { fetchTasks, addTask } from "./operations";

Зміни на:

import { fetchTasks, addTask, deleteTask } from "./operations";
2. Додаємо deleteTask.fulfilled

У extraReducers, після addTask.fulfilled, додай:

builder.addCase(deleteTask.fulfilled, (state, action) => {
  const index = state.items.findIndex(
    task => task.id === action.payload.id
  );


  state.items.splice(index, 1);
});
Розберемо дуже уважно

Після видалення сервер повертає видалену задачу:

action.payload

Наприклад:

{
  id: "2",
  text: "Зробити домашнє завдання",
  completed: true
}

Спочатку шукаємо її в Redux:

const index = state.items.findIndex(
  task => task.id === action.payload.id
);

Наприклад:

state.items


0 → Вивчити Redux
1 → Зробити домашнє завдання ← знайшли
2 → Повторити createAsyncThunk

findIndex() поверне:

1

Потім:

state.items.splice(index, 1);

означає:

видалити з масиву один елемент починаючи з позиції index.

Але зараз є важливий момент ⚠️

У твоїх старих тестових задачах немає id, як ми вже з'ясували.

Тому цей код поки не зможе нормально працювати з ними.

Ми вже створили deleteTask, але кнопку видалення поки не робимо.

Спочатку нам потрібно переконатися, що MockAPI повертає id для задач. Це буде наступний маленький крок.

Тому зараз:

Додай імпорт deleteTask.
Додай builder.addCase(deleteTask.fulfilled, ...).
Перевір, що проєкт запускається без синтаксичних помилок.

Не тестуй видалення з інтерфейсу — кнопки ще немає.

==================================

Але ми зіткнулися з важливою особливістю наших тестових даних: старі задачі не мають id. Тому перед кнопкою видалення треба це виправити.

Крок 14.3. Перевіряємо id у задач

Зараз нічого в React не змінюємо.

Просто відкрий у браузері наш endpoint:

Перевірити задачі в MockAPI

Подивись на результат.

Нам потрібно побачити щось таке:
[
  {
    "id": "1",
    "text": "Вивчити Redux",
    "completed": false
  },
  {
    "id": "2",
    "text": "Зробити домашнє завдання",
    "completed": true
  }
]

Якщо id є — чудово.

Цей крок потрібен, тому що далі ми зробимо:

кнопка Delete
      ↓
task.id
      ↓
dispatch(deleteTask(task.id))
      ↓
DELETE /tasks/:id

Без id ми не зможемо сказати серверу, яку саме задачу потрібно видалити.

========================


якщо ти бачиш такий результат 

[
  {
    "text": "Вивчити Redux",
    "completed": false
  },
  {
    "text": "Зробити домашнє завдання",
    "completed": true
  },
  {
    "text": "Повторити createAsyncThunk",
    "completed": false
  },
  {
    "text": "Вивчити React",
    "completed": false,
    "id": "1"
  },
  {
    "text": "Додати нотатник",
    "completed": false,
    "id": "2"
  }
]

це насправді дуже хороший навчальний момент: ми бачимо, чому id потрібен для CRUD.

Крок 14.4. Очищаємо старі тестові задачі

Щоб далі не плутатися, залишимо тільки задачі з id.

Відкрий у MockAPI Resource data → tasks.

Заміни дані на:

[
  {
    "text": "Вивчити React",
    "completed": false,
    "id": "1"
  },
  {
    "text": "Додати нотатник",
    "completed": false,
    "id": "2"
  }
]

Натисни Update.

Після цього /tasks повинен повертати тільки:

[
  {
    "text": "Вивчити React",
    "completed": false,
    "id": "1"
  },
  {
    "text": "Додати нотатник",
    "completed": false,
    "id": "2"
  }
]
Навіщо ми це робимо?

Тепер кожна задача має:

{
  id,
  text,
  completed
}

і ми можемо однозначно сказати:

deleteTask(task.id)

«Сервере, видали саме цю задачу».

Поки що тільки очисти старі задачі й перевір /tasks.

====================

Крок 14.5. Додаємо кнопку Delete

Тепер у кожної задачі є:

{
  id,
  text,
  completed
}

Тому можемо передати id у deleteTask.

Відкрий App.jsx.

Зараз у тебе список приблизно такий:

<ul>
  {tasks.map(task => (
    <li key={task.id}>
      {task.text}
    </li>
  ))}
</ul>

Заміни його на:

<ul>
  {tasks.map(task => (
    <li key={task.id}>
      {task.text}


      <button onClick={() => dispatch(deleteTask(task.id))}>
        Видалити
      </button>
    </li>
  ))}
</ul>
Не забудь імпорт

Зараз:

import { fetchTasks, addTask } from "./redux/operations";

зміни на:

import { fetchTasks, addTask, deleteTask } from "./redux/operations";
Що відбувається при натисканні?

Наприклад, наша задача:

{
  id: "1",
  text: "Вивчити React",
  completed: false
}

Користувач натискає:

Видалити

виконується:

dispatch(deleteTask(task.id))

тобто:

dispatch(deleteTask("1"))

Далі:

dispatch
   ↓
deleteTask("1")
   ↓
axios.delete("/tasks/1")
   ↓
MockAPI
   ↓
deleteTask.fulfilled
   ↓
state.items.splice(...)
   ↓
React перемальовує список
Перевірка

На сторінці повинно бути:

Вивчити React       [Видалити]
Додати нотатник      [Видалити]

Натисни Видалити біля однієї задачі.

Вона повинна:

зникнути зі сторінки;
зникнути з MockAPI;
після перезавантаження сторінки більше не з'явитися.

Зараз робимо тільки це.

========================

Крок 15. Зміна статусу completed

Тепер реалізуємо Update з CRUD.

Зараз задача має:

{
  id: "1",
  text: "Вивчити React",
  completed: false
}

Коли користувач натискає checkbox, ми хочемо змінити:

false → true

або:

true → false

Для цього будемо використовувати HTTP-метод PUT.

15.1. Створюємо toggleCompleted

Відкрий:

src/redux/operations.js

Після deleteTask додай:

export const toggleCompleted = createAsyncThunk(
  "tasks/toggleCompleted",
  async task => {
    const response = await axios.put(
      `https://64f9c6874098a7f2fc14f7c7.mockapi.io/tasks/${task.id}`,
      {
        completed: !task.completed,
      }
    );


    return response.data;
  }
);
Що передаємо в toggleCompleted?

Ми передаємо всю задачу:

dispatch(toggleCompleted(task));

Наприклад:

{
  id: "1",
  text: "Вивчити React",
  completed: false
}

Тоді:

!task.completed

перетворить:

false → true

А якщо було:

true

отримаємо:

false
Що відправляємо на сервер?

Ось ця частина:

{
  completed: !task.completed,
}

означає, що ми не передаємо весь об'єкт, а змінюємо тільки completed.

Запит буде:

PUT /tasks/1

з даними:

{
  "completed": true
}

Сервер поверне оновлену задачу:

{
  id: "1",
  text: "Вивчити React",
  completed: true
}

і ми повернемо її через:

return response.data;
Поки що важливо

Ми тільки створили асинхронну операцію.

Поки що:

checkbox не додаємо;
tasksSlice не змінюємо;
toggleCompleted не запускаємо.

Зараз перевір тільки, що після додавання цього коду немає помилок.

=========================

Крок 15.2. Оновлюємо задачу в Redux

Тепер toggleCompleted може відправити PUT на сервер, але Redux ще не знає, що робити з відповіддю сервера.

Додамо обробку:

toggleCompleted.fulfilled
1. Змінюємо імпорт

Відкрий:

src/redux/tasksSlice.js

Зараз:

import { fetchTasks, addTask, deleteTask } from "./operations";

Зміни на:

import {
  fetchTasks,
  addTask,
  deleteTask,
  toggleCompleted,
} from "./operations";
2. Додаємо fulfilled

У extraReducers після deleteTask.fulfilled додай:

builder.addCase(toggleCompleted.fulfilled, (state, action) => {
  const index = state.items.findIndex(
    task => task.id === action.payload.id
  );


  state.items.splice(index, 1, action.payload);
});
Що тут відбувається?

Сервер повертає оновлену задачу:

action.payload

Наприклад:

{
  id: "1",
  text: "Вивчити React",
  completed: true
}

Спочатку шукаємо цю задачу в Redux:

const index = state.items.findIndex(
  task => task.id === action.payload.id
);

Наприклад:

0 → id "1" ← знайшли
1 → id "2"

index буде:

0

Потім:

state.items.splice(index, 1, action.payload);

означає:

Видалити стару версію задачі та вставити на її місце оновлену.

Схема
Стара задача


{
  id: "1",
  completed: false
}


        ↓ PUT


MockAPI


        ↓


Нова задача


{
  id: "1",
  completed: true
}


        ↓


toggleCompleted.fulfilled


        ↓


Redux state оновлюється

Поки що checkbox ще не підключаємо.

Зараз просто перевір, що після додавання цього коду проєкт запускається без помилок.

============================================

Крок 15.3. Додаємо checkbox

Відкрий:

src/App.jsx

Знайди місце, де ми виводимо список задач:

<ul>
  {tasks.map(task => (
    <li key={task.id}>
      {task.text}


      <button onClick={() => dispatch(deleteTask(task.id))}>
        Видалити
      </button>
    </li>
  ))}
</ul>

Заміни на:

<ul>
  {tasks.map(task => (
    <li key={task.id}>
      <input
        type="checkbox"
        checked={task.completed}
        onChange={() => dispatch(toggleCompleted(task))}
      />


      {task.text}


      <button onClick={() => dispatch(deleteTask(task.id))}>
        Видалити
      </button>
    </li>
  ))}
</ul>
Не забудь імпорт

Було:

import { fetchTasks, addTask, deleteTask } from "./redux/operations";

Зроби:

import {
  fetchTasks,
  addTask,
  deleteTask,
  toggleCompleted,
} from "./redux/operations";
Що тепер відбувається?

Наприклад:

{
  id: "1",
  text: "Вивчити React",
  completed: false
}

На сторінці:

☐ Вивчити React     [Видалити]

Натискаємо checkbox:

☑ Вивчити React     [Видалити]

І запускається:

dispatch(toggleCompleted(task))

Далі:

checkbox
   ↓
toggleCompleted(task)
   ↓
PUT /tasks/1
   ↓
MockAPI змінює completed
   ↓
toggleCompleted.fulfilled
   ↓
Redux оновлює task
   ↓
React перемальовує checkbox
Перевірка

Зроби так:

Натисни checkbox.
Він повинен перейти з ☐ у ☑.
Перезавантаж сторінку.
Після перезавантаження статус повинен залишитися.
Натисни ще раз.
Має повернутися ☐.
Ще раз онови сторінку — статус повинен зберегтися.

Якщо все це працює — у нас вже повністю працює CRUD:

CREATE → POST
READ   → GET
UPDATE → PUT
DELETE → DELETE

===========================


Крок 16. Додаємо pending та rejected для addTask

Зараз для fetchTasks у нас уже є:

pending
fulfilled
rejected

А для addTask ми поки обробляємо тільки:

fulfilled

Тому зараз виправимо це.

16.1. Додаємо pending

Відкрий:

src/redux/tasksSlice.js

Перед:

builder.addCase(addTask.fulfilled, ...)

додай:

builder.addCase(addTask.pending, state => {
  state.isLoading = true;
});

Тобто буде:

builder.addCase(addTask.pending, state => {
  state.isLoading = true;
});


builder.addCase(addTask.fulfilled, (state, action) => {
  state.items.push(action.payload);
});
Що це означає?

Коли ми запускаємо:

dispatch(addTask(text));

createAsyncThunk спочатку створює:

addTask.pending

і ми говоримо Redux:

state.isLoading = true;

Тобто:

почали запит
    ↓
isLoading = true
16.2. Додаємо rejected

Після addTask.fulfilled додай:

builder.addCase(addTask.rejected, (state, action) => {
  state.isLoading = false;
  state.error = action.payload;
});

Тепер логіка така:

addTask
   │
   ├── pending
   │      ↓
   │   isLoading = true
   │
   ├── fulfilled
   │      ↓
   │   додаємо задачу
   │
   └── rejected
          ↓
       isLoading = false
       error = помилка
Але є одна маленька поправка

У fulfilled теж потрібно повернути:

state.isLoading = false;
state.error = null;

Тому зроби addTask.fulfilled таким:

builder.addCase(addTask.fulfilled, (state, action) => {
  state.isLoading = false;
  state.error = null;
  state.items.push(action.payload);
});
В результаті блок addTask має бути:
builder.addCase(addTask.pending, state => {
  state.isLoading = true;
});


builder.addCase(addTask.fulfilled, (state, action) => {
  state.isLoading = false;
  state.error = null;
  state.items.push(action.payload);
});


builder.addCase(addTask.rejected, (state, action) => {
  state.isLoading = false;
  state.error = action.payload;
});

Поки що нічого іншого не змінюємо.

Перевір, що проєкт запускається без помилок.

====================================

Крок 17. Прибираємо дублювання в extraReducers

Зараз у нас багато однакового коду:

state.isLoading = true;

і:

state.isLoading = false;
state.error = action.payload;

Замість того щоб писати це багато разів, створимо дві функції.

17.1. Створюємо handlePending

У tasksSlice.js, перед createSlice, додай:

const handlePending = state => {
  state.isLoading = true;
};

Тепер замість:

builder.addCase(fetchTasks.pending, state => {
  state.isLoading = true;
});

зможемо написати:

builder.addCase(fetchTasks.pending, handlePending);
17.2. Створюємо handleRejected

Одразу після handlePending додай:

const handleRejected = (state, action) => {
  state.isLoading = false;
  state.error = action.payload;
};

Тепер замість:

builder.addCase(fetchTasks.rejected, (state, action) => {
  state.isLoading = false;
  state.error = action.payload;
});

можемо написати:

builder.addCase(fetchTasks.rejected, handleRejected);
17.3. Поки що замінюємо тільки fetchTasks

Не поспішай змінювати все.

Знайди:

builder.addCase(fetchTasks.pending, (state) => {
  state.isLoading = true;
});

заміни на:

builder.addCase(fetchTasks.pending, handlePending);

І:

builder.addCase(fetchTasks.rejected, (state, action) => {
  state.isLoading = false;
  state.error = action.payload;
});

заміни на:

builder.addCase(fetchTasks.rejected, handleRejected);
Тепер структура буде така:
const handlePending = state => {
  state.isLoading = true;
};


const handleRejected = (state, action) => {
  state.isLoading = false;
  state.error = action.payload;
};


const tasksSlice = createSlice({
  // ...


  extraReducers: builder => {
    builder.addCase(fetchTasks.pending, handlePending);


    builder.addCase(fetchTasks.fulfilled, (state, action) => {
      state.isLoading = false;
      state.error = null;
      state.items = action.payload;
    });


    // ...
    
    builder.addCase(fetchTasks.rejected, handleRejected);
  },
});
Головна ідея

Ми нічого не змінили в логіці програми.

Було:

fetchTasks.pending
      ↓
окрема функція


addTask.pending
      ↓
окрема функція

А тепер:

fetchTasks.pending ──┐
                     ├──→ handlePending
addTask.pending ─────┘

Тобто одна функція обробляє однакову логіку для різних операцій.

Поки що заміни тільки fetchTasks.pending і fetchTasks.rejected.

Перевір, що все працює.

============================================


Крок 17.1. Використовуємо handlers для всіх операцій

Зараз у тебе ще є дублювання:

builder.addCase(addTask.pending, (state) => {
  state.isLoading = true;
});

Заміни на:

builder.addCase(addTask.pending, handlePending);

І:

builder.addCase(addTask.rejected, (state, action) => {
  state.isLoading = false;
  state.error = action.payload;
});

заміни на:

builder.addCase(addTask.rejected, handleRejected);
Додамо pending/rejected для deleteTask

Зараз у тебе є тільки:

builder.addCase(deleteTask.fulfilled, ...)

Перед ним додай:

builder.addCase(deleteTask.pending, handlePending);

Після fulfilled додай:

builder.addCase(deleteTask.rejected, handleRejected);
Те саме для toggleCompleted

Перед:

builder.addCase(toggleCompleted.fulfilled, ...)

додай:

builder.addCase(toggleCompleted.pending, handlePending);

Після fulfilled додай:

builder.addCase(toggleCompleted.rejected, handleRejected);
У результаті extraReducers буде приблизно таким:
extraReducers: builder => {
  builder.addCase(fetchTasks.pending, handlePending);


  builder.addCase(fetchTasks.fulfilled, (state, action) => {
    state.isLoading = false;
    state.error = null;
    state.items = action.payload;
  });


  builder.addCase(fetchTasks.rejected, handleRejected);


  builder.addCase(addTask.pending, handlePending);


  builder.addCase(addTask.fulfilled, (state, action) => {
    state.isLoading = false;
    state.error = null;
    state.items.push(action.payload);
  });


  builder.addCase(addTask.rejected, handleRejected);


  builder.addCase(deleteTask.pending, handlePending);


  builder.addCase(deleteTask.fulfilled, (state, action) => {
    const index = state.items.findIndex(
      task => task.id === action.payload.id
    );


    state.items.splice(index, 1);
  });


  builder.addCase(deleteTask.rejected, handleRejected);


  builder.addCase(toggleCompleted.pending, handlePending);


  builder.addCase(toggleCompleted.fulfilled, (state, action) => {
    const index = state.items.findIndex(
      task => task.id === action.payload.id
    );


    state.items.splice(index, 1, action.payload);
  });


  builder.addCase(toggleCompleted.rejected, handleRejected);
}
Що ми щойно вивчили

Тепер кожна асинхронна операція має три можливі стани:

             createAsyncThunk
                    │
          ┌─────────┼─────────┐
          ↓         ↓         ↓
       pending   fulfilled  rejected
          │         │         │
          ↓         ↓         ↓
      loading     успіх      помилка

А однакова логіка винесена в:

handlePending
handleRejected

Це і є той самий принцип зі твого конспекту:

Скорочуємо код редюсерів

Зроби ці заміни й перевір GET, додавання, видалення та checkbox.

===============================

готовий файл

import { createSlice } from "@reduxjs/toolkit";
import {
  fetchTasks,
  addTask,
  deleteTask,
  toggleCompleted,
} from "./operations";

const initialState = {
  items: [],
  isLoading: false,
  error: null,
};

const handlePending = state => {
  state.isLoading = true;
};

const handleRejected = (state, action) => {
  state.isLoading = false;
  state.error = action.payload;
};

const tasksSlice = createSlice({
  name: "tasks",
  initialState,
  reducers: {},

  extraReducers: builder => {
    // FETCH
    builder.addCase(fetchTasks.pending, handlePending);

    builder.addCase(fetchTasks.fulfilled, (state, action) => {
      state.isLoading = false;
      state.error = null;
      state.items = action.payload;
    });

    builder.addCase(fetchTasks.rejected, handleRejected);

    // ADD
    builder.addCase(addTask.pending, handlePending);

    builder.addCase(addTask.fulfilled, (state, action) => {
      state.isLoading = false;
      state.error = null;
      state.items.push(action.payload);
    });

    builder.addCase(addTask.rejected, handleRejected);

    // DELETE
    builder.addCase(deleteTask.pending, handlePending);

    builder.addCase(deleteTask.fulfilled, (state, action) => {
      state.isLoading = false;
      state.error = null;

      const index = state.items.findIndex(
        task => task.id === action.payload.id
      );

      state.items.splice(index, 1);
    });

    builder.addCase(deleteTask.rejected, handleRejected);

    // TOGGLE COMPLETED
    builder.addCase(toggleCompleted.pending, handlePending);

    builder.addCase(toggleCompleted.fulfilled, (state, action) => {
      state.isLoading = false;
      state.error = null;

      const index = state.items.findIndex(
        task => task.id === action.payload.id
      );

      state.items.splice(index, 1, action.payload);
    });

    builder.addCase(toggleCompleted.rejected, handleRejected);
  },
});

export const tasksReducer = tasksSlice.reducer;

=======================

Крок 18. Фінальна перевірка

Ми реалізували весь основний матеріал уроку.

1. Redux Store
store
  ↓
tasks
  ├── items
  ├── isLoading
  └── error
2. createAsyncThunk

Створили 4 асинхронні операції:

fetchTasks()
addTask()
deleteTask()
toggleCompleted()
3. CRUD
Операція	HTTP	Що робить
fetchTasks	GET	отримує задачі
addTask	POST	додає задачу
toggleCompleted	PUT	змінює статус
deleteTask	DELETE	видаляє задачу
4. Стани асинхронної операції

Для кожної операції Redux Toolkit автоматично створює:

pending
fulfilled
rejected

Ми навчилися обробляти їх через:

builder.addCase(...)
5. Прибрали дублювання

Замість десятків однакових:

state.isLoading = true;

використовуємо:

const handlePending = state => {
  state.isLoading = true;
};

А помилки:

const handleRejected = (state, action) => {
  state.isLoading = false;
  state.error = action.payload;
};
Головна схема всього додатка

Ось це я б обов'язково показав учням наприкінці уроку:

                React
                  │
                  │ dispatch()
                  ↓
        createAsyncThunk
                  │
                  ↓
              Axios
                  │
                  ↓
              MockAPI
                  │
                  │ response
                  ↓
        pending / fulfilled / rejected
                  │
                  ↓
             tasksSlice
                  │
                  ↓
             Redux Store
                  │
                  ↓
                React

Наприклад, додавання задачі:

Користувач вводить задачу
          ↓
handleSubmit()
          ↓
dispatch(addTask(text))
          ↓
createAsyncThunk
          ↓
POST /tasks
          ↓
MockAPI
          ↓
addTask.fulfilled
          ↓
state.items.push(action.payload)
          ↓
React показує нову задачу