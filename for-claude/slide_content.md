# Slide content and narration

## 1. Surface defects as texture
**Takeaway:** Compare handcrafted texture features with ResNet50 for hot-rolled steel defect classification.
**On-slide:** Six defect classes · 1,200 images · shared evaluation split
**Speaker cue:** This study asks how compact texture descriptors compare with transfer learning under a common protocol.
**Visual:** Steel texture motif or `visuals/fig_pipeline_canva.png` as a subtle reference.

## 2. Why texture matters
**Takeaway:** Steel defects can be recognized through local changes in image texture.
**On-slide:** Local intensity patterns carry useful class information. Automated recognition could support visual inspection.
**Speaker cue:** Many surface defects do not have simple object boundaries, so texture is a useful framing for classification.
**Visual:** Magnified texture crop or simple local-pattern illustration.

## 3. Six defect classes, one dataset
**Takeaway:** The experiment uses a balanced six-class subset of NEU.
**On-slide:** Crazing · Inclusion · Patches · Pitted surface · Rolled-in scale · Scratches. 200 images per class.
**Speaker cue:** The subset totals 1,200 grayscale images, with 200 selected per category.
**Visual:** Six labeled swatches or class tiles. Do not fabricate sample images; use supplied figures or clearly illustrative textures.

## 4. A controlled comparison
**Takeaway:** Every model uses the same stratified split.
**On-slide:** 1,200 total → 960 train / 240 test. 80/20 stratified split · seed 42 · 128×128 pixels.
**Speaker cue:** Keeping the split constant makes the model comparison more interpretable.
**Visual:** 80/20 split diagram.

## 5. Two routes to a prediction
**Takeaway:** Compare engineered descriptors against a pretrained deep network.
**On-slide:** LBP + GLCM → SVM / k-NN / random forest. ImageNet pretrained ResNet50 → six-class head.
**Speaker cue:** Both branches predict labels for the same 240 test images.
**Visual:** Two-branch workflow; `visuals/fig_pipeline_canva.png` may guide layout.

## 6. Preprocessing, tested as a change
**Takeaway:** The image pipeline was evaluated against raw images.
**On-slide:** Histogram equalization → Gaussian smoothing (σ=0.8) → min-max normalization [0,1].
**Speaker cue:** The processed images were retained alongside raw images to measure the preprocessing effect.
**Visual:** `visuals/fig_preprocessing.png`.

## 7. Handcrafted features capture texture
**Takeaway:** LBP and GLCM encode complementary texture information.
**On-slide:** LBP: local binary patterns. GLCM: neighboring intensity relationships. Features feed conventional classifiers.
**Speaker cue:** These compact descriptors summarize image texture before classification.
**Visual:** Small explanatory schematic, not a dense equation slide.

## 8. ResNet50 transfers learned features
**Takeaway:** A pretrained network supplies features for the defect labels.
**On-slide:** ImageNet-pretrained ResNet50 · new six-class head · reported best model kept the backbone frozen.
**Speaker cue:** Transfer learning reuses learned image representations when the target dataset is limited.
**Visual:** Simplified backbone and classification-head diagram.

## 9. ResNet50 led on raw accuracy
**Takeaway:** ResNet50 achieved the highest nominal test accuracy.
**On-slide:** Frozen ResNet50 98.75% (237/240); raw SVM 97.08% (233/240); processed SVM 94.17% (226/240); random forest 88.75% (213/240); k-NN 87.50% (210/240).
**Speaker cue:** The chart reports test accuracy for valid configurations only.
**Visual:** Editable horizontal bar chart. `visuals/fig_comparison.pdf` may guide recreation.

## 10. The top scores remain close
**Takeaway:** The accuracy gap does not establish a winner.
**On-slide:** Top two differ by four test images. Their 95% confidence intervals overlap. One test image is about 0.42 percentage points.
**Speaker cue:** The CNN also used the test set for epoch selection, which can bias its reported score upward.
**Visual:** Highlight the four-image difference and show interval overlap without inventing interval endpoints.

## 11. The augmentation run failed
**Takeaway:** The augmentation experiment cannot support a performance claim.
**On-slide:** Normalized [0,1] images plus brightness option collapsed to blank images in a synthetic check (mean 0, standard deviation 0). RQ4 remains unanswered.
**Speaker cue:** The likely implementation issue was brightness transformation and input scaling. The original experiment was not repeated with a corrected configuration.
**Visual:** Input → brightness option → blank output schematic. Optional source: `visuals/fig_canva_lessons.png`.

## 12. A useful baseline, with next steps
**Takeaway:** Handcrafted SVM is competitive, but stronger evaluation is needed.
**On-slide:** Separate validation set · multiple stratified splits · tune classical models · repair and rerun augmentation.
**Speaker cue:** These results provide a reproducible baseline for this subset, not a definitive ranking across all steel-defect datasets.
**Visual:** Four-step next-work plan or restrained closing summary.
