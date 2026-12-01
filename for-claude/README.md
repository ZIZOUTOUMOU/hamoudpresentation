# Claude PowerPoint brief: steel surface defect classification

Create a polished, visual, academic 12-slide PowerPoint presentation using the content and supplied visuals in this folder. The topic is a controlled comparison of handcrafted texture features and ResNet50 transfer learning for six hot-rolled steel surface defect classes.

## Output
- Deliver an editable .pptx with exactly 12 slides total, including the opening slide.
- Use 16:9 widescreen, clean academic styling, strong contrast, concise wording, and large readable labels.
- Build diagrams, cards, and charts with editable PowerPoint elements where practical. Use the supplied images as source visuals, not as entire slide backgrounds.
- Keep the narrative evidence-led. Do not invent results, methods, citations, or claims.
- Distinguish measured findings from limitations and proposed future work.
- Do not claim that ResNet50 is definitively superior: the reported 95% confidence intervals overlap, and the CNN test set was also used for model selection.
- The augmentation result is invalid and must be described as a diagnosed implementation failure, not a model result.
- Add brief speaker notes with the key explanation for each slide if supported.

## Design guidance
Use a restrained industrial palette: deep navy, cool steel blue, teal accents, and restrained orange for cautions. Pair a strong sans-serif heading with a highly readable body font. Use one central idea per slide, short labels, and visual variety. Avoid decorative filler and dense paragraphs.

## Suggested 12-slide story
1. **Surface defects as texture** — Controlled comparison of handcrafted features and ResNet50 for hot-rolled steel. Use a strong steel texture image or a simple visual motif.
2. **Why texture matters** — Defects often appear as local texture changes, making automated recognition an image-classification task relevant to inspection.
3. **Six defect classes, one dataset** — NEU subset, 1,200 grayscale images, 200 per class: crazing, inclusion, patches, pitted surface, rolled-in scale, scratches.
4. **A controlled comparison** — 960 training and 240 test images; stratified 80/20 split, random seed 42, images resized to 128×128. Same split for models.
5. **Two routes to a prediction** — Branch A: LBP + GLCM descriptors with SVM, k-NN, and random forest. Branch B: ImageNet-pretrained ResNet50 with a six-class head. Both evaluated on the same test set.
6. **Preprocessing, tested as a change** — Histogram equalization, Gaussian smoothing (σ=0.8), min-max normalization to [0,1]. Raw and processed images were both retained.
7. **Handcrafted features capture texture** — LBP encodes local binary patterns; GLCM summarizes neighboring intensity relationships. Explain the complementary role in one simple diagram.
8. **ResNet50 transfers learned features** — Explain pretrained backbone and classification head. The reported best configuration used a frozen backbone.
9. **ResNet50 led on raw accuracy** — Show a horizontal bar chart: frozen ResNet50 98.75% (237/240); raw SVM 97.08% (233/240); processed SVM 94.17% (226/240); random forest 88.75% (213/240); k-NN 87.50% (210/240). Label as test accuracy.
10. **The top scores remain close** — ResNet50’s nominal advantage over raw SVM is four images. Their 95% confidence intervals overlap. One test image equals about 0.42 percentage points. Note test-set reuse for CNN epoch selection as a limitation.
11. **The augmentation run failed** — With normalized [0,1] input and the Keras brightness option, a synthetic check produced blank images (mean 0, standard deviation 0). Therefore RQ4 could not be answered. Future rerun should remove brightness or use compatible scaling and match the training schedule.
12. **A useful baseline, with next steps** — Handcrafted SVM is competitive in this subset; no definitive model ranking. Recommend separate validation data, multiple stratified splits, tuning classical models, and correcting/rerunning augmentation.

## Accuracy and wording notes
Use these exact values: 0.9708 (SVM raw), 0.9417 (SVM processed), 0.8875 (random forest), 0.8750 (k-NN), 0.9875 (frozen ResNet50). Round consistently when presenting percentages. The study has 240 test images. Avoid describing the evaluated six-class subset as the full NEU dataset. Avoid saying augmentation improves or reduces accuracy because that experiment was invalid.

## Supplied visuals
See `visuals/`. Use them where they fit the story and preserve truthful labels. `fig_preprocessing.png` shows raw and processed image examples. `fig_pipeline_canva.png` is a pipeline illustration. `fig_cm_svm.png` is the preprocessed SVM confusion matrix. `fig_comparison.pdf` is a source comparison chart that can guide recreation. `fig_canva_results.png` and `fig_canva_lessons.png` are supplementary Canva visuals. `reference_example_esp32.jpg` is a style reference only, not a steel defect image.

Keep visuals legible and do not infer specifics from low-resolution imagery. If you recreate a chart, use the exact values above and clearly mark the axis as accuracy.
