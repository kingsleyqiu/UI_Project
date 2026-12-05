# Pip’s Pizza Ordering Assistant

SOFE 4850U · Ontario Tech University · Fall 2026 · Group 10  
Aryan Kumar, Qian Qiu, and Mohit Gajula

Pip is a desktop prototype for ordering pizza by voice, text, or on-screen choices. Orders, payments, and pickup or delivery estimates are simulated.

## Start from the downloaded ZIP

1. On the GitHub **main** branch, choose **Code → Download ZIP**.
2. Extract the ZIP and open its top-level folder, usually `UI_Project-main`.
3. Open the `pip-prototype` folder. It contains `index.html`, `css`, and `js`. Keep these files together.

### Text mode (fastest)

Double-click `pip-prototype/index.html` to open it in your browser. Choose **Type my answers**. You can type responses or click the suggested answers. This mode needs no installation, terminal, or internet connection.

### Voice mode

Use desktop **Google Chrome**, a working microphone, an internet connection for speech recognition, and **Python 3** to serve the files locally. The app needs no API key, package install, or build step.

1. Open a terminal **inside the extracted `pip-prototype` folder** (the folder containing `index.html`).
2. Start the local server using the command for your computer.

   **Windows (PowerShell or Command Prompt)**

   ```powershell
   py -3 -m http.server 8765 --bind 127.0.0.1
   ```

   If `py` is unavailable but `python --version` reports Python 3, use `python -m http.server 8765 --bind 127.0.0.1` instead.

   **macOS or Linux**

   ```sh
   python3 -m http.server 8765 --bind 127.0.0.1
   ```

3. Keep the terminal open and visit <http://127.0.0.1:8765> in Chrome.
4. Choose **Talk to Pip**. Allow microphone access when Chrome prompts you. If Pip is waiting for your answer, click the mic next to the answer box. Use **Read replies aloud** to control spoken replies.
5. When finished, press **Ctrl+C** in the terminal to stop the server.

If the browser shows a directory listing instead of Pip, restart the server from the folder that contains `index.html`. If port 8765 is in use, replace it with 8766 in the command and open <http://127.0.0.1:8766>. If the mic is blocked, check Chrome’s site permissions or continue by typing in the same answer field.

## Try a complete order

Choose **Pickup → Medium → Thin crust → Pepperoni → 1 → Demo card**. At review, check the order ticket and select **Place order**. Pip shows a simulated order number, pickup time, and location. You can also speak or type **“a medium thin crust pepperoni pizza for pickup”** and answer the remaining questions.

To try error recovery at the toppings step, enter **“pepperoni and anchovies”**. Pip explains that anchovies are unavailable and offers **Just pepperoni** while keeping the selected size and crust. If speech recognition gets a word wrong, edit the displayed text or press **Esc** to stop the timed send. If it has already sent, use **Edit** on the order ticket.

## Project files and optional tests

- [Conversation flow and demo scenarios](pip-prototype/conversation-flow.md)
- [Prototype documentation](pip-prototype/README.md)
- [System design](docs/system-design.md)
- [Original project scope](docs/original-project-scope.md)
- [Figma design](https://www.figma.com/design/jpanhlrVfSLkbHgu6wJa6c?node-id=2-80)

To run the language parser tests, open a terminal in `pip-prototype` and run `node --test tests/nlu.test.js` with Node.js 18 or later. Node.js is only needed for these tests.

Project changes are developed on individual branches and integrated into `main` through pull requests.
