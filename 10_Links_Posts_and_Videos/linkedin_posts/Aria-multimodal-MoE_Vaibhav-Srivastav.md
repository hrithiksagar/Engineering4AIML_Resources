# Aria multimodal MoE by Vaibhav Srivastav

- **Link:** <https://www.linkedin.com/posts/vaibhavs10_rhymesai-released-aria-multimodal-moe-activity-7250074608962297856-c5EP>
- **Author:** Vaibhav Srivastav (Hugging Face)
- **Posted:** 10 Oct 2024 (date decoded from the post id)
- **Plan day:** D22, D25

## Summary

Announces Rhymes.AI's **Aria**, an open multimodal mixture-of-experts model: 3.9B active / 25.3B total parameters, 64K-token context, Apache 2.0 licence, claimed by the post to beat GPT-4o and Gemini Flash. Training used about 7.5T tokens in four stages (language pretraining, multimodal pretraining, long-context, high-quality post-training). Architecture: a vision encoder that handles native aspect ratios at three resolution modes plus a multimodal MoE decoder with 66 experts per layer (2 shared, 6 activated per token).

## In this repo

Original list entry **35** and `TXT_1`. The old note called this 'a multimodal model for emotion recognition'; the post is actually about a general multimodal MoE LLM.
