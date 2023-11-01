Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * We randomly alternate between the words 'big' and 'large' for our sprite/scene names; pick one. I prefer large, to follow the tee-shirt size convention -- it makes it more obvious what the next size up and down would be (Extra-small, small, medium, large, extra large)
  * There is a file `carrot_demo.gd` which should have a hyphen, not an underscore. This should be caught by our delinter.
  * Onion.tscn's DirtParticles visibility rect is surprisingly narrow. It should be much larger.
  * Change titles like "EX Hungry Moles" to "Hungry Moles EX" so they alphabetize better
  * veggie/onion tilesets often use non-veggie/onion tile names. For example, `puzzle-tile-set-onion.tres` and `puzzle-tile-set-veggies.tres` both refer to `'blocks.png'`
  * There's some nonsensical comments `"We don't add moles during line clear events -- the playfield"`
  * environment-shadows.gd shouldn't be in the 'lemon' subfolder
  * Remove redundant run() comments from `level-trigger-effects.gd`, like for `AdvanceSharksEffect`.
  * Sort `utils.gd` and the corresponding tests in `test-utils.gd`.
  * I don't think mole.gd and shark.gd need to initialize `'_states = $States'` in `enter_tree`
----
  * The logic for converting 'box ints' into points is in two places (spears.gd and the regular scoring logic.) Combine it into one place.
  * Make sure no sounds are going to the master bus by mistake
----
  * The 'advance twice bug' in Moles and Sharks might be fixed with the new "level trigger effect priority" parameter we've already added, which guarantees level trigger effects will be fired in a specific order. If so, it would be nice to remove these redundant "don't advance twice" mechanics from our code.