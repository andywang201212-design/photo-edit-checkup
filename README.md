# Photo Edit Checkup

An Agent Skill by Aggiii for planning and reviewing small edits to existing photos. It writes a prompt you can paste into an editor and tells you exactly where to look for unintended changes. If you already have a result, it can help you decide whether to repair that copy or go back to the original.

## Quick start

1. Unzip the release. Import the `photo-edit-checkup` folder into an assistant that supports Agent Skills. In a text-only chat, you can also paste the contents of `SKILL.md` as instructions.
2. Describe one change and a detail you want to protect. You can start without a photo.
3. Paste the resulting prompt into your preferred editor with the original image. For example, you can use Aggiii's [AI Image Editor](https://aggiii.com/ai-image-editor). The Skill works independently of the editor.

Try this request in your assistant.

> Change the red canvas of my tote to forest green. Keep the black straps and the printed words “Market No. 7”.

A useful edit prompt will isolate the canvas, preserve its weave and leave the print intact. When you get the result, zoom in on the stitching where each strap meets the bag. Check the period after “No” and the spacing before “7”.

## Review a result

Label the two images “original” and “edited” and include your request. For a text-only assistant, describe the difference you noticed. Ask which image to use for the next pass. A small leftover shadow may be fixable on the edited copy. A distorted product label is a reason to return to the original.

## Examples

Each example includes a request, a suggested response and a way to check the result.

- [Remove a cable without breaking the grout lines](examples/object-removal.md)
- [Replace a background behind a mug handle](examples/background-replacement.md)
- [Recover the correct lettering on a bottle](examples/photo-review.md)

## Privacy and license

The Skill consists of plain text instructions. No scripts, API keys or network calls are required by the Skill itself. Your assistant and any editor you use handle your inputs under their own terms. Share only photos you have permission to use.

The Skill and these examples are released under the [MIT License](LICENSE).
