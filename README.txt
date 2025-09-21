1.Dataset Creation

These notebooks are used to generate the preference datasets required for DPO training.

Phase1_dataset_creation.ipynb: (Phase 1) Creates the initial "bootstrapping" dataset. It uses the Gemini API to generate both "chosen" (good) and "rejected" (bad) reasoning paths for questions from the GSM8K dataset.

Phase3_generate_candidates.ipynb: (Preparation for Phase 2/3) Uses the fine-tuned Phase 1 model to generate multiple reasoning candidates for each prompt.

phase3-dataset_creation.ipynb: (Phase 2/3) Uses Gemini as a judge to select the best ("chosen") and worst ("rejected") paths from the candidates generated in the previous step. This creates the preference dataset for the next round of DPO.

think_dataset_cretion.ipynb: (Phase 4) Creates the experimental dataset for teaching the model the <think> tag structure.

2.Model Training

These notebooks perform the DPO and SFT training.

dpo-phase-1.ipynb: (Phase 1) Fine-tunes the base Gemma model using the dataset from Phase1_dataset_creation.ipynb.

dpo-phase-2.ipynb: (Phase 2) Continues DPO training on the Phase 1 model using the dataset from the mixed-generation phase.

dpo-phase-3.ipynb: (Phase 3) Performs the final round of DPO alignment using the self-generated preference dataset.

dpo_phase4.ipynb: (Phase 4) Trains the experimental model on the <think> tag dataset.

sft.ipynb: Trains the SFT baseline model for comparison. This model is trained only on the "chosen" paths from the DPO datasets.

3.Evaluation

These notebooks are used to evaluate the performance of all models.

BaseModel_Test_*.ipynb: Evaluates the unmodified Gemma-3-4B-IT on the GSM8K and AQUA-RAT benchmarks.

Phase1Model_Test_*.ipynb: Evaluates the model after the first phase of DPO training.

Phase2Model_Test_*.ipynb: Evaluates the model after the second phase of DPO training.

phase4_model_*.ipynb: Evaluates the experimental Phase 4 model.

SFT_model_*.ipynb: Evaluates the SFT baseline model.

judge_evaluation.ipynb: Performs the qualitative evaluation using Gemini as an "LLM-as-a-Judge" to rank the reasoning quality of the base, SFT, and DPO models.