# SCRIPTS Walkthrough: From Hand Photos to a Playable Game


**All commands are run from the top-level folder** (the one that contains `DATA` and `SCRIPTS`), not from inside `SCRIPTS`.

| Step | Script | Do you run it? | Reads | Creates |
|---|---|---|---|---|
| 0 | `eda.py` | Yes | HaGRID (online) | `DATA/rps_data` (already provided) |
| 1 | `eda_plots.py` | Yes | `DATA/rps_data` | brightness (and hand-area) plots |
| 2 | `preprocess.py` | Yes | `DATA/rps_data` | `DATA/rps_manifest.csv`, `split_summary.csv` |
| 3 | `model.py` | Yes | `DATA/rps_manifest.csv` | trained model, confusion matrix, reports |
| 4 | `rps_game.py` | Yes | saved model | the game |

---

## Step 0: Where the images come from (`eda.py`)
`eda.py` is the script we used to make the dataset. It pulled 1,500 random photos for each of three HaGRID gestures (fist, palm, and peace sign), cropped each hand using its bounding box, resized the crop to 224 x 224, and saved it as rock, paper, or scissors. It also saved a metadata file for each gesture that records which person (`user_id`) is in each photo. That `user_id` is going to matter a lot in Step 2.

Downloads the Annotaion files from the HaGRID repository, as well as the 4500 images to be used in the project!

## Step 1: Look at the data first (`eda_plots.py`)

**The question:** Before we build anything, do the three gestures look similar enough in lighting and hand size that the model could cheat?

```
python3 SCRIPTS/eda_plots.py
```

It measures the brightness of every image and saves a plot comparing the three gestures and plots how big the hand is in the original photo.

**Look for:** Do the brightness distributions for rock, paper, and scissors overlap, or does one gesture sit in much darker or lighter photos? Does the amount of space each hand gesture take up vary between the gestures? Is there any gestures with a large amount of varierty in the space they take up?

**Your turn:** If one gesture was always darker, what could go wrong with the model?

## Step 2: Clean the data and split it by person (`preprocess.py`)

**The question:** How do we make sure that a good test score means "works on someone new" and not "memorized people it already saw"?

```
python3 SCRIPTS/preprocess.py
```

This script does four things:
1. Combines the three metadata files and rewrites the file paths so they work on any computer.
2. Checks every image (it exists, opens, is 224 x 224 RGB, and is not an exact duplicate) and removes problem images.
3. Records brightness and sharpness for each image. These are saved for analysis, and no images are removed for them.
4. **Splits the data into train, validation, and test sets by `user_id`**, about 70% / 15% / 15%, so every person lands in exactly one set. Afterward it checks this, and the script stops with an error if anyone shows up in two sets.

It creates `DATA/rps_manifest.csv` (one row per image, with a `split` column) and `OUTPUT/split_summary.csv`.

**Look for:** The table of images per split. The three counts should add up to about 4,500, and the script prints that no person appears in more than one split.

**Your turn:** Find the line that checks for overlap. Then explain in your own words why a random image-by-image split would make the test accuracy look better than it should.

## Step 3: Train and evaluate the model (`model.py`)

**The question:** Can a model that already knows a lot about images learn our three gestures, and how much of it should we retrain?

```
python3 SCRIPTS/model.py
```

The model is MobileNetV2, which was pretrained on millions of everyday photos. Training happens in two stages:

1. **Stage 1:** Keep the pretrained part frozen and train only a new output layer that chooses between rock, paper, and scissors.
2. **Stage 2:** Unfreeze the top 10, then 30, then 50 layers of the pretrained model and fine-tune each one with a much smaller learning rate. The validation loss decides which depth is best.

A few things to notice:
- **Early stopping** ends training when the validation results stop improving, which prevents overfitting.
- The image scaling and random flips, rotations, zooms, and brightness changes are built into the model. That is also why the game can hand it raw webcam pixels later.
- **The test set is only touched once**, at the very end, after the best depth is already chosen.

It creates these files in `OUTPUT/`: `rps_mobilenetv2.keras` (the model), `fine_tune_search.csv`, `classification_report.csv`, and `confusion_matrix.png`.

**Look for:**
- `fine_tune_search.csv`: which depth had the lowest validation loss?
- Test accuracy and per-gesture recall, and whether the printed goals (80% accuracy, 70% recall for every gesture) say `True`.
- The **majority-class baseline** in the terminal output. This one is only printed and not saved, so copy it down for your write-up.
- The confusion matrix. Which gestures get mixed up?

**Your turn:** Try changing the list of fine-tune depths or the learning rate in `main()` and see what happens to the validation results. Then write a short interpretation of the confusion matrix for your README: which gestures are confused, and why do you think so?

## Step 4: Play the game (`game_logic.py`, `gesture_classifier.py`, `rps_game.py`)

**The question:** Does the model hold up when a real person is in front of a webcam?

```
python3 SCRIPTS/rps_game.py
```

Three small files work together:
- `game_logic.py` has the rules (rock beats scissors, scissors beats paper, paper beats rock, and matching moves tie), the computer's random move, and the scoreboard.
- `gesture_classifier.py` loads your saved model and turns a webcam image into a prediction and a confidence score.
- `rps_game.py` runs the webcam loop: press **SPACE** for a 3-second countdown, **R** to reset the score, and **Q** to quit.

**Tips:**
- Run `model.py` first, because the game needs `OUTPUT/rps_mobilenetv2.keras`.
- Fit your whole hand inside the green box. The model was trained on hand crops, so a hand sticking out of the box will confuse it.
- On a Mac you may need to allow camera access for your terminal or IDE.

**Your turn:** Try to make it fail. Change the lighting, the background, or the distance from the camera. Do the mistakes match what you saw in the confusion matrix?

---

## If something goes wrong

- **File not found errors:** Make sure you are running from the top-level folder and that you ran the steps in order.
- **`pip install tensorflow` fails:** Use Python 3.12 or 3.13. TensorFlow does not have a build for 3.14.
- **"Model not found" in the game:** Run `model.py` first.