# ☁️ Airgramm

---

## 🇬🇧 English

### What is Airgramm?

Airgramm is a messenger that lives in a single HTML file — `airgramm.html`. No installation, no server, no account: just open the file in a browser and start chatting. Messages fly to the other person as animated clouds. You can create or join rooms, change your display name, and use built-in widgets (calculator, notes, timer, stopwatch, password generator, temperature converter) on the side panel.

### How to start chatting

1. **Get the file.** Download `airgramm.html` from this repository (Code → Download ZIP, or `git clone`).
2. **Open it in a browser.** Double-click the file, or drag it into Chrome, Firefox, Edge or Safari.  
   If Safari complains about WebSocket, run a local server: `python -m http.server 8000` and open `http://localhost:8000`.
3. **Enter your name.** Type any name (for example, `Alex`) or press **🎲 Random name**. The name is saved in your browser — you won't need to enter it again.
4. **Create a room.** Press **+** in the top-left of the sidebar, type a room name (for example, `Friends`) and press **Join**.
5. **Invite your friend.** Send them the same `airgramm.html` file (or a link to this repository). They open it in their own browser, enter their own name, press **+** and join the **same room name**.
6. **Write a message.** Type in the input field at the bottom and press **Enter** (or the paper-plane button). The message flies away as a cloud and appears in the chat for everyone in the room.

**Rules to remember**

| Rule | Explanation |
|---|---|
| Room name is the key | `Friends`, `friends` and `FRIENDS` are the same room — case does not matter. |
| Your name can be anything | Names are only for display; several people with different names can be in the same room. |
| Make the room name unique | Anyone who types `test` will land in the same chat. For a private conversation use something like `our_room_2024_xyz`. |
| Rooms are saved locally | The list of rooms and message history are stored in your browser's `localStorage`. |

**Testing alone on one computer**

Open `airgramm.html` in **two different browsers** (or one normal window + one incognito window). Enter **different names** in each, join a room with the **same name** in both, and send a message from one — it will appear in the other.

---

## 🇷🇺 Русский

### Что такое Airgramm?

Airgramm — это мессенджер, который живёт в одном HTML-файле — `airgramm.html`. Ни установки, ни сервера, ни аккаунта: откройте файл в браузере и начинайте общаться. Сообщения летят собеседнику в виде анимированных облачков. Можно создавать комнаты и входить в них, менять отображаемое имя и пользоваться встроенными виджетами (калькулятор, заметки, таймер, секундомер, генератор паролей, конвертер температур) на боковой панели.

### Как начать переписываться

1. **Скачайте файл.** Скачайте `airgramm.html` из этого репозитория (Code → Download ZIP, или `git clone`).
2. **Откройте его в браузере.** Дважды кликните по файлу или перетащите его в Chrome, Firefox, Edge или Safari.  
   Если Safari ругается на WebSocket, поднимите локальный сервер: `python -m http.server 8000` и откройте `http://localhost:8000`.
3. **Введите имя.** Напишите любое имя (например, `Алексей`) или нажмите **🎲 Случайное имя**. Имя сохранится в браузере — при следующем открытии вводить его не придётся.
4. **Создайте комнату.** Нажмите **+** в левом верхнем углу сайдбара, введите название комнаты (например, `Друзья`) и нажмите **Войти**.
5. **Позовите друга.** Перешлите ему тот же файл `airgramm.html` (или ссылку на репозиторий). Он открывает его у себя, вводит своё имя, нажимает **+** и входит в комнату с **тем же названием**.
6. **Напишите сообщение.** Наберите текст в поле ввода внизу и нажмите **Enter** (или кнопку с самолётиком). Сообщение улетает облачком и появляется в чате у всех, кто в этой комнате.

**Что важно помнить**

| Правило | Пояснение |
|---|---|
| Название комнаты — это ключ | `Друзья`, `друзья` и `ДРУЗЬЯ` — одна и та же комната, регистр не важен. |
| Имя может быть любым | Имена нужны только для отображения; в одной комнате может быть сколько угодно человек с разными именами. |
| Название комнаты лучше делать уникальным | Все, кто введёт `test`, попадут в один чат. Для приватной беседы используйте что-то вроде `наша_комната_2024_xyz`. |
| Комнаты сохраняются локально | Список комнат и история сообщений хранятся в `localStorage` вашего браузера. |

**Проверка на одном компьютере**

Откройте `airgramm.html` в **двух разных браузерах** (или в обычном окне и в инкогнито). Введите в каждом **разные имена**, войдите в комнату с **одинаковым названием** в обоих окнах и отправьте сообщение из одного — оно появится в другом.
