# Ryland Grace Bot

A chatbot that talks like Ryland Grace, the science teacher from Andy Weir's *Project Hail Mary*. Ask it a science question and it answers in character: curious, a bit goofy, and careful to keep the real science accurate. It can also draw pictures.

It runs in a Jupyter notebook and uses the OpenAI API.

## Setup

You need Python 3.13 (the version this was built with) and an [OpenAI API key](https://platform.openai.com/api-keys) on an account with credit.

1. Clone the repo:

   ```bash
   git clone https://github.com/CyberSyam007/ryland-grace-bot.git
   cd ryland-grace-bot
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   .venv\Scripts\activate          # Windows
   source .venv/bin/activate       # macOS or Linux
   ```

3. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a file named `.env` in the project folder with your key:

   ```
   OPENAI_API_KEY=your-key-here
   ```

   Git ignores this file, so your key stays on your computer.

## Usage

Open `bot.ipynb` in VS Code or Jupyter, select the `.venv` kernel, and run the cells from top to bottom. Then change the message in the last cell:

```python
chat_grace("Why is the sky blue?", [])
```

To get a picture, include the word "image" in your message:

```python
chat_grace("Give me an image of Rocky", [])
```

Each request is charged to your OpenAI account. Image requests also generate a text reply, so they are charged for both.

## Customizing

- **Personality:** edit `system_message` in the notebook.
- **Chat model:** change `MODEL`.
- **Image model:** change `model` in the `openai.images.generate` call.

## Current limitations

- The bot doesn't remember earlier messages by itself. To continue a conversation, pass the previous messages as the second argument, as a list of `{"role": ..., "content": ...}` dictionaries.
- There is no chat window yet. Gradio is installed for adding one later.

## Disclaimer

This is an unofficial fan project, not affiliated with or endorsed by Andy Weir, his publishers, or the makers of the film. The bot is an AI playing a fictional character and can make mistakes, so check anything important.
