# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- Github Repo Link: https://github.com/ARTariqDev/SnapInventory
- **Live app:** *https://wmcccjbrdtrumeoeh8nfma.streamlit.app/*

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   *Write your 1–2 line answer here.*

   for the officd equipment i first tried setting min confidence to 1.0 and nothing showed up then kept lowering it until something showed up (at the 0.40 mark).
   Only then did some object start showing up.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   *Write your 1–2 line answer here.*
   

 implemented filter_predictions() in inventory.py.

keeps each prediction when prediction["confidence"] >= threshold without modyfying the original predictions list and preserving the original list order as well.


3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   *Write your 1–2 line answer here.*

   too low and low confidence items (that are likely to be classified incorrectly) could cause problems. too high and the model might not pick up anything it all even if it is correct in predidcting them with a lower confidence rating (around 0.7 maybe?).
