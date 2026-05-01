# Intro to FastAPI
---

## What This Is
This is a basic FastAPI WebAPi usage by a beginner.
---

## Key Learnings

> - I learnt what an API is.
> - Learnt that the laptop acts as a server that responds to the Get requests that trigger when the url is entered.
> - The Get run's the functions with the parameters entered in the url.
> - Understood that any Python function can be made accessible over the internet through an API — this is how ML models get served to users.
---

## How to Run

```bash
git clone https://github.com/Abhilash-Bogavalli/intro-to-fastapi.git
cd intro-to-fastapi
pip install fastapi uvicorn
python3 -m uvicorn main:app --reload
```
---
## Endpoints
- GET /             → Returns hello world message
- GET /greet?name=  → Returns personalised greeting  
- GET /stats?text=  → Returns word count and character count

---

## References

Used the following websites to learn

> - https://claude.ai/ 

---

## Author

**Abhilash Bogavalli**  
[GitHub](https://github.com/Abhilash-Bogavalli) · 
