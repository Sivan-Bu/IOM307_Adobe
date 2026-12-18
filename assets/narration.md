# Trust in Practice · English narration

The main film uses a synthetic American English female voice. No voice actor or Adobe spokesperson participated. The six chapters follow the supplied campaign transcript. The narration was synthesised locally and mixed with the supplied instrumental score. No campaign text, video or original audio was transmitted to a speech service.

## Model and voice

- [Kokoro-82M v1.0](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad. Its published model card lists Apache 2.0. See the [Apache licence](https://www.apache.org/licenses/LICENSE-2.0).
- [af_heart](https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md) is the stock American English voice from the model’s published voice list.
- The [ONNX conversion and voice bank](https://github.com/thewh1teagle/kokoro-onnx/releases/tag/model-files-v1.0) supplied the int8 model and voice vector. [kokoro-onnx](https://pypi.org/project/kokoro-onnx/0.6.1/) ran the model locally. The campaign package needs only the rendered MP4 and captions. No weights, voice vectors or synthesis software are included in those files.

## Film production

Trust in Practice (58.625 s) follows a red ribbon through a sequence of original 3D scenes. The first review in the example Ledger is on working day 10. The website offers a further follow-up on day 15. The original six-part narration and score are retained.

In Their Own Words (30 s) uses a layered folded-paper bird. The voices are af_bella (illustrator), am_michael (specialist) and af_heart (closing line). The script is fictional. The on-screen roles are not interviews.

The landing page uses three silent five-second loops. Each combines an AI-generated studio scene with a separately rendered animation. The people and product images are illustrative. The framing control demonstrates an extended composition, without applying a live generative model or uploading an image.
