This project is in an early state - there is lots left to do.

## New Actions

### Generic

ReplaceImage - Replaces an image on the card with another from the local file system.

LayerRange - Enable a given number of ordered layers (ie. to show mana cost or card power).

### InDesign

ParagraphStyle - Change the style of the paragraph.

CharacterStyle - Change the style of a character range.

## Improvements to Actions

Add formatting support to the [[Text|Text Action]] action, so that **bold** and _italic_ text can be added where required.

## Fixes

Illustrator cards are currently exporting smaller than expected - the PNG exporter doesn't have a 'dpi' setting, so we might need to increase the 'scale' properties to cover a 416% size increase (300 dpi / 72 dpi = 4.16)