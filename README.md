# Ilhum

**An AI-assisted story development workspace built with Next.js, TypeScript and LLM APIs.**

Ilhum turns scattered inspirations (notes, links, documents) into structured story material. It assembles the user's sources into context for an LLM, generates characters through conversation, and converts AI output into an interactive story flowchart.

![Ilhum workspace with three inspirations added](assets/ilhum-workspace.png)

## Highlights

| What it demonstrates | How |
|---|---|
| **LLM API integration** | A Next.js API route sits between the browser and OpenRouter, so the API key stays server-side and never reaches the client |
| **Context assembly** | Text, URL and document inspirations are combined with conversation history to build the prompt context for each request |
| **Structured AI output** | AI-generated story structures are parsed into nodes and edges and rendered as an interactive graph |
| **Full-stack TypeScript** | React frontend, typed application logic and server-side API routes in one Next.js app |

## 1. Problem

Story ideas come from many places: notes, links, documents, conversations. Keeping them organized while developing characters, plots and structure is hard, and generic chat tools forget or ignore that material.

Ilhum brings it into one workspace. Users collect inspirations, talk to an assistant that uses them as context, generate character profiles, and visualize the narrative as a flowchart.

## 2. Architecture

Ilhum is a Next.js application with a React frontend and a server-side API route.

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Inspirations and Chat State]
    B --> D[Next.js API Route]
    D --> E[OpenRouter API]
    E --> D
    D --> B
    B --> F[Chat Interface]
    B --> G[Interactive Story Flowchart]
```

**Request flow**

1. The user adds inspirations (text, URLs, uploaded text documents) and sends a prompt.
2. The frontend sends the prompt, conversation history and inspirations to the API route.
3. The API route builds the prompt and context, then calls OpenRouter using the server-side key.
4. The response returns to the frontend. For flowchart requests, the output is parsed into nodes and edges.
5. The UI renders the chat reply, character profile or interactive flowchart.

| Layer | Responsibility |
|---|---|
| Frontend | UI, inspiration collection, conversation state, flowchart visualization |
| API route | Prompt and context construction, communication with the AI provider, key isolation |
| AI provider | OpenRouter generates responses |
| Flowchart | AI-generated structure converted to nodes and edges (React Flow) |

## 3. Tech Stack

| Technology | Purpose |
|---|---|
| TypeScript | Application logic and type safety |
| React | Interactive user interface |
| Next.js | Application framework and API routes |
| React Flow (@xyflow/react) | Interactive flowchart visualization |
| OpenRouter API | LLM access |
| CSS | Interface styling |
| npm | Dependency management |

## 4. Running Ilhum Locally

This guide assumes you have never done this before. Follow every step in order and do not skip any. It works for **Windows**, **macOS** and **Linux**. Where steps differ, there is a section for each system.

### Step 0: What you are about to do

You will do five things:

1. Install two programs: **Node.js** (runs the app) and **Git** (downloads the code).
2. Download the Ilhum code.
3. Get a free key from OpenRouter (this lets Ilhum talk to the AI).
4. Put that key in a small file.
5. Start the app and open it in your browser.

You will type commands into a **terminal**. A terminal is a window where you type instructions and press **Enter** to run them. Type each command exactly as shown, or copy and paste it.

> **Tip:** Lines starting with `#` are comments for you to read. Do not type them.

---

### Step 1: Open a terminal

**Windows**
1. Press the **Windows key** on your keyboard.
2. Type `PowerShell`.
3. Click **Windows PowerShell** (or press Enter).
4. A blue or black window opens. This is your terminal.

**macOS**
1. Press **Command (⌘) + Space** to open Spotlight search.
2. Type `Terminal`.
3. Press **Enter**.
4. A white or black window opens. This is your terminal.

**Linux**
1. Press **Ctrl + Alt + T**. This works on most Linux systems.
2. If nothing happens, open your applications menu, search for `Terminal`, and click it.

---

### Step 2: Install Node.js and Git

Ilhum needs **Node.js version 20 or newer** (the "LTS" version is the right one). Pick your system below.

#### Windows

**Option A: easiest, with clicking**
1. Open your browser and go to **https://nodejs.org**.
2. Click the big green button that says **LTS**. A file downloads.
3. Open the downloaded file (it ends in `.msi`).
4. Click **Next** on every screen, accept the license, and click **Install**. Click **Yes** if Windows asks for permission.
5. Click **Finish**.
6. Go to **https://git-scm.com/download/win**. The download starts by itself.
7. Open the downloaded file and click **Next** on every screen, then **Install**, then **Finish**.

**Option B: faster, with typing.** In PowerShell, type these two lines, pressing Enter after each:

```powershell
winget install OpenJS.NodeJS.LTS
winget install Git.Git
```

**IMPORTANT:** After installing, **close PowerShell completely** (click the X) and **open it again** (Step 1). The new programs will not be found until you do this.

#### macOS

**Option A: easiest, with clicking**
1. Open your browser and go to **https://nodejs.org**.
2. Click the big green **LTS** button. A file ending in `.pkg` downloads.
3. Open it and click **Continue** and **Install** until it says it is done. Type your Mac password if asked.
4. Git: in Terminal, type `git --version` and press Enter. If a box pops up asking to install "command line developer tools", click **Install** and wait for it to finish.

**Option B: with Homebrew** (if you already have it)

```bash
brew install node git
```

**IMPORTANT:** After installing, **close Terminal** (press **Command + Q**) and **open it again**.

#### Linux

Pick the line that matches your system. You will be asked for your password. When you type it, nothing appears on screen. That is normal. Type it and press Enter.

**Ubuntu / Debian / Linux Mint** (this uses `nvm`, which gets a current Node.js):

```bash
sudo apt update
sudo apt install -y git curl
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Now **close the terminal and open a new one** (Step 1), then run:

```bash
nvm install --lts
```

**Fedora**

```bash
sudo dnf install -y nodejs npm git
```

**Arch / Manjaro / CachyOS**

```bash
sudo pacman -S --needed nodejs npm git
```

---

### Step 3: Check that everything installed

In your terminal (a fresh one!), type these three commands, one at a time, pressing Enter after each:

```bash
node -v
npm -v
git --version
```

**What you should see:** three version numbers, like this (your numbers may be different):

```
v22.11.0
10.9.0
git version 2.47.0
```

- `node -v` must show **v20 or higher**. If it shows `v18` or lower, install the newer LTS again.
- If you see **"command not found"** or **"is not recognized"**, the program is not installed correctly, or you did not close and reopen the terminal. Go back to Step 2.

---

### Step 4: Download the Ilhum code

First, go to a folder where you want to keep the project.

**Windows (PowerShell)**

```powershell
cd $HOME\Documents
```

**macOS / Linux**

```bash
cd ~/Documents
```

Now download the code, then go inside the new folder:

```bash
git clone https://github.com/ahadcs20-byte/Ilhum.git
cd Ilhum
```

You are now **inside** the Ilhum folder. To check, list what is inside:

**Windows:** `dir`  **macOS / Linux:** `ls`

You should see files such as `package.json`, `README.md` and a folder called `app` or `src`. If you do, good.

---

### Step 5: Install the project's pieces

Ilhum is built from many small packages. This command downloads them all:

```bash
npm install
```

Wait. This can take **1 to 5 minutes**. Lots of text will scroll by. That is normal. It is finished when you can type again and see the cursor blinking on a new line.

> **Windows only:** if you see an error saying **"running scripts is disabled on this system"**, run this once, type `Y` if asked, then try `npm install` again:
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```
>
> Alternatively, use **Command Prompt** (search for `cmd`) instead of PowerShell. The same commands work there.

---

### Step 6: Get your free OpenRouter key

The key is like a password that lets Ilhum ask the AI questions.

1. Go to **https://openrouter.ai** in your browser.
2. Click **Sign In** and create an account (Google or GitHub sign-in is fastest).
3. After signing in, open the **Keys** page (**https://openrouter.ai/keys**).
4. Click **Create Key**.
5. Give it any name, such as `ilhum`, and click **Create**.
6. A long key appears, starting with `sk-or-`. **Copy it now.** You may not be able to see it again.

> **Keep this key secret.** Never post it online, never put it in your code, and never upload it to GitHub. Anyone with the key can use your account.

---

### Step 7: Create the key file

**This file does not exist yet. You create it.** It is not included in the download on purpose, because it holds your secret key. Its name starts with a dot, so most file managers hide it.

The file must be named exactly `.env.local` and must be in the Ilhum folder, in the same place as `package.json`.

First check you are in the right folder:

**Windows (PowerShell):** `dir package.json`
**macOS / Linux:** `ls package.json`

If it says the file is not found, use `cd` to go into the Ilhum folder first.

Now create the file. Replace `sk-or-your-real-key` with your real key. No spaces around `=` and no quotation marks.

**Windows (PowerShell)**

```powershell
Set-Content .env.local "OPENROUTER_API_KEY=sk-or-your-real-key"
```

Use this command instead of Notepad. Notepad often saves the file as `.env.local.txt`, which Ilhum will not read.

**macOS / Linux**

```bash
echo 'OPENROUTER_API_KEY=sk-or-your-real-key' > .env.local
```

#### Check that it worked

**Windows:**
```powershell
dir -Force
type .env.local
```

**macOS / Linux:**
```bash
ls -a
cat .env.local
```

You should see `.env.local` in the list and your line printed. The `-a` and `-Force` options are needed because the file is hidden.

To see it in a file manager: **Linux** press **Ctrl + H**. **macOS Finder** press **Command + Shift + .**. **Windows Explorer** choose **View > Show > Hidden items** and also tick **File name extensions**.

#### Important

- Never upload this file to GitHub. Run `git status` and make sure `.env.local` is not listed. If it is, add `.env.local` to `.gitignore`.
- If you change the key later, stop the app (**Ctrl + C**) and run `npm run dev` again. The file is only read at startup.
### Step 8: Start Ilhum

```bash
npm run dev
```

Wait a few seconds. You should see something like:

```
▲ Next.js
- Local:   http://localhost:3000
✓ Ready
```

**Do not close this terminal window.** The app is running inside it. Closing it stops Ilhum.

---

### Step 9: Open Ilhum in your browser

1. Open any browser (Chrome, Firefox, Edge, Safari).
2. Click the address bar at the top.
3. Type **http://localhost:3000** and press **Enter**.

Ilhum should appear (it looks like the workspace screenshot at the top of this README). Add an inspiration and send a message to the AI to test it.

---

### Step 10: Stop and start again later

- **To stop Ilhum:** click the terminal window and press **Ctrl + C** (on Mac too, use Control, not Command).
- **To start it again later:**
  1. Open a terminal (Step 1).
  2. Go to the folder: `cd ~/Documents/Ilhum` (macOS/Linux) or `cd $HOME\Documents\Ilhum` (Windows).
  3. Run `npm run dev`, then open http://localhost:3000.

You do **not** need to repeat the install steps.

---

### If something goes wrong

| Problem | What to do |
|---|---|
| `node` / `npm` / `git` "not found" or "not recognized" | Close the terminal, open a new one, and try again. If it still fails, reinstall (Step 2). |
| `npm install` fails with an error | Check `node -v` shows v20 or higher. Check your internet. Run `npm install` again. |
| **"running scripts is disabled"** (Windows) | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, or use Command Prompt (`cmd`). |
| **"Port 3000 is already in use"** | Something else is using that port. Run on another port: `npm run dev -- -p 3001`, then open http://localhost:3001. |
| Page opens but the AI does not answer | Check that `.env.local` is in the Ilhum folder, the key is correct, and there are no spaces or quotes. |
| Changed `.env.local` but nothing changed | Stop the app (**Ctrl + C**) and start it again with `npm run dev`. Environment files are only read at startup. |
| Error about **401 / unauthorized / invalid key** | The key is wrong or was deleted. Create a new one at openrouter.ai/keys and update `.env.local`. |
| Error about credits or payment | Your OpenRouter account may need credits, or the selected model may not be free. Check your OpenRouter account. |
| `.env.local` file not visible in the folder | Files starting with a dot are hidden. Windows: `dir -Force`. macOS/Linux: `ls -a`. |

### Available commands

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build the application for production |
| `npm run start` | Start the production server (run `build` first) |
| `npm run lint` | Run ESLint |

## 5. Usage

### Collect inspirations
- Add text inspirations.
- Add URL-based inspirations.
- Upload supported text-based documents.
- Remove inspirations from the workspace.

![Inspirations panel with a text, a URL and a document added](assets/ilhum-inspirations.png)

*The inspirations panel. Each added item shows its type (TEXT, URL or DOCUMENT) and can be removed with the × button.*

### AI story development
- Send prompts to the AI story assistant.
- Collected inspirations are included as context for each request.
- Continue developing the story through conversation.

![Chat: asking for a three-act structure](assets/ilhum-chat-0.1.png)

*Asking for a three-act structure. The reply builds on the cartographer, caravan and star-chart material from the added inspirations.*

![Chat: asking for three suspects](assets/ilhum-chat-0.2.png)

*A follow-up in the same conversation, asking for three possible suspects and their motives.*

### Character generation
Generate character profiles from the ongoing conversation and the collected inspirations.

![Character profiles generated into the chat](assets/ilhum-character.png)

*The Characters button in the Studio panel generates profiles (background, personality, arc, relationships) into the chat.*

### Story flowchart
Generate a visual story structure. The AI's output is converted into nodes and connections and displayed as an interactive flowchart.

![Interactive story flowchart built with React Flow](assets/ilhum-flowchart.png)

*The Flowchart tab: a linear sequence of story beats that splits into three branches at the map decision, each with its own outcome. The controls at the bottom left zoom, fit the view and lock the canvas.*

## 6. Engineering Challenges and Current Limitations

Ilhum is an evolving personal project, and these are the areas I am actively working on:

- **Structured output reliability:** The flowchart depends on the model returning data in a format the app can parse. Malformed or unexpected output must be handled.
- **State management:** Inspirations, messages and flowchart state live in frontend state and are not yet persisted.
- **Maintainability:** Much of the logic is concentrated in the main frontend page and should be split into modules.
- **Testing:** Automated tests are not implemented yet.
- **Chat rendering:** Replies are shown as plain text, so markdown syntax such as `**bold**`, headings and tables appears as raw characters (visible in the screenshot below).

![Long character profile showing raw markdown syntax in the chat](assets/ilhum-tests.png)

*A long generated reply. Markdown is not rendered, and a relationship table appears as raw pipes and dashes.*

## 7. Roadmap

- [ ] Validate AI-generated output against a schema, with error handling and retry for malformed responses
- [ ] Add automated tests, including a fixed set of prompts to check flowchart generation quality
- [ ] Refactor the frontend into reusable components and modules
- [ ] Render markdown in chat replies (headings, bold, tables)
- [ ] Add persistent storage (database) for inspirations, conversations and flowcharts
- [ ] Containerize with Docker and add a CI pipeline (lint, build, tests)
- [ ] Improve flowchart editing and story organization
- [ ] Add export and project management features

---

Ilhum is a personal project exploring AI-assisted creative workflows, LLM API integration, structured AI output and interactive visualization.
