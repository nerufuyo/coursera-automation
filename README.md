<img src=".github/banner.jpg" alt="Coursera Automation, video speed control and a quiz helper: 1x, 1.5x, 2x, 3x, 4x and 5x, each one bigger and leaning further" width="100%">

# Coursera Automation

A Chrome extension with two tools for Coursera: a speed control for the videos, and a quiz helper that runs on your own machine.

> This project is for educational purposes only. Please ensure compliance with your institution's academic policies and Coursera's terms of service.

## Video speed

Buttons for 1x, 1.5x, 2x, 3x, 4x and 5x, or type anything from 0.1 to 10. Your last speed is saved with Chrome sync and used on the next video.

To install it, open `chrome://extensions`, turn on Developer mode, click "Load unpacked" and pick this folder. There is no build step, and this part needs nothing else.

## Quiz helper

Off until you enable it in the popup. This is how an answer gets picked:

1. The extension reads the question and its options from the page.
2. It sends them to a small server on your own machine, `http://localhost:8000/answer`.
3. If `transformers` is installed, the server asks `distilbert-base-cased-distilled-squad`.
4. If not, it goes by rules: about 50 facts typed into `ai_backend.py` (the capital of France, what DNS stands for), then keywords and the length of each option.
5. If the server isn't running, the extension takes the first option with a word like "true", "always" or "all" in it. Failing that, the longest one.
6. It clicks the match. It does not submit the quiz.

A small panel on the page counts questions found and answered, and shows the last confidence. The accuracy has not been measured, so check the answers before you submit.

The server is FastAPI. `./deploy.sh` sets up its virtual environment, asks about the optional packages and runs `advanced_test.py`. After that, `./start_backend.sh` starts it on port 8000 with `GET /`, `GET /health`, `POST /answer` and `POST /batch-answer`.

**Disclaimer**: This tool is for educational assistance only. Users are responsible for ensuring compliance with their institution's academic integrity policies and Coursera's terms of service.
