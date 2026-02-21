# rank-cat-expression-legibility

A vector function that ranks cat images by the legibility of each cat's facial expression — how clearly the face communicates an emotional or mental state.

## What It Does

Given an array of cat photos, `rank-cat-expression-legibility` returns a probability vector scoring each image by how readable the cat's face is. Images where the cat's expression is vivid and unmistakable score highest. Images where the face is neutral, blank, turned away, or otherwise impossible to read score lowest.

This is not a beauty contest. The function does not judge whether a cat is attractive, well-groomed, or photogenic. It does not prefer one emotion over another. A cat caught mid-sneeze in a moment of pure grotesque surprise can outrank a serene, classically pretty cat whose face communicates nothing. The only question is: looking at this cat's face, could you describe what it appears to be feeling or thinking?

## Input

The function accepts an array of images (minimum 2). Each image should be a photo of a cat whose facial expression will be evaluated.

```
[image, image, image, ...]
```

Any cat, any setting, any level of photographic polish. The function handles the rest.

## Output

A probability vector — an array of numbers (one per input image) that sum to approximately 1. Higher scores indicate more legible facial expressions. The scores define a relative ranking over the input set.

## What It Evaluates

The function assesses three qualities for each image. All three must converge for a face to rank at the top.

### 1. Intensity of Expression

How far the cat's facial features have departed from a calm, neutral resting state. The baseline is familiar: eyes at a relaxed middle width, ears upright and still, mouth closed, whiskers at a natural splay. The function measures how dramatically the features have moved away from this default:

- **Eyes:** Wide open with surprise, narrowed with suspicion, locked in predatory focus, or squeezed shut in contentment
- **Ears:** Pricked sharply forward in curiosity, flattened sideways in annoyance, or rotated back in fear
- **Mouth:** Open mid-meow, visible tongue, bared teeth
- **Whiskers:** Fanned forward, pulled tight against the face

A face doing something pronounced scores high. A face sitting in relaxed neutrality scores low. This quality is emotion-agnostic — it measures magnitude, not meaning.

### 2. Coherence of Narrative

Whether the facial features work together to suggest a single, identifiable emotional or mental state. A face can be intense without being readable — if the ears suggest fear while the eyes suggest curiosity and the mouth could be a yawn or a hiss, the overall impression is ambiguous.

Coherence is high when every feature reinforces the same story: wide eyes locked on a target, ears pricked forward, whiskers fanned out — all pointing to alert, focused attention. Coherence is low when the features contradict each other or produce no unified impression.

The test: could a viewer describe what the cat appears to be feeling in a single sentence, without hesitating? If yes, coherence is high. If the viewer would struggle or hedge, coherence is low.

### 3. Visibility of Detail

Whether the cat's key expressive features — eyes, ears, mouth, and whiskers — are clearly presented and discernible in the image. This is the prerequisite that makes the other two evaluations possible. You cannot read a face you cannot see.

A face scores low on visibility when it is:
- Turned away from the camera
- Buried in a blanket or behind an object
- Hidden in deep shadow
- Cropped out of the frame
- Blurred by motion

A face scores high when every feature is plainly visible and easy to examine. This is not a judgment of photographic artistry — a grainy phone photo with a clear, full view of the face outranks a beautifully composed shot where the face is in profile or partially obscured.

## How the Qualities Interact

The three qualities form an interdependent system:

- **Intensity without coherence** produces a face that is doing something but saying nothing — active features that don't add up to a readable state.
- **Coherence without intensity** produces a face that is technically readable but uninteresting — the expression can be named, but only as "calm" or "neutral."
- **Intensity and coherence without visibility** produce a photo that might contain a wonderfully expressive cat but fails to show it to the viewer.

The highest-ranking images are those where all three qualities converge: the face is doing something pronounced, the features tell a unified story, and every detail is plainly visible.

## Use Cases

- **Social media curation:** Surface the most expressive, reaction-worthy cat photos from a large batch for posting.
- **Shelter adoption pages:** Identify photos where a cat's face radiates personality — curiosity, playfulness, warmth — to catch potential adopters' attention.
- **Personal photo management:** Sort through hundreds of photos of your cat and find the ones where the cat's face is truly alive and readable.
- **Content creation:** Quickly identify the strongest, most captionable shots from a photo session without manually reviewing every image.
- **Captioning and meme selection:** Find faces that tell such a clear story they practically caption themselves.