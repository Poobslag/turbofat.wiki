Refactoring week occurs every two months. It's good for code to have time to rest, where we can clean up technical debt.

# Refactoring backlog

  * There is a file `carrot_demo.gd` which should have a hyphen, not an underscore. This should be caught by our delinter.
  * Onion.tscn's DirtParticles visibility rect is surprisingly narrow. It should be much larger.
  * Sort `utils.gd` and the corresponding tests in `test-utils.gd`.
  * Make sure no sounds are going to the master bus by mistake