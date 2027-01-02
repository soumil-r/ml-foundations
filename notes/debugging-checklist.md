# Debugging checklist v0

1. Before a block of operations on matrices, assert the shapes of the matrices and the expected shape of the result, to catch broadcasting errors, especially when using them for the first time or when they've just been declared.
2. When doing gradient descent, always check that it both didn't diverge and did arrive (check that ‖∇L‖ is below a preset tolerance).
3. When computing gradients or derivatives, compute them analytically and numerically, and assert that the absolute difference is within a tolerance.
4. Use Restart Kernel and Run All Cells, so that old notebook state can't silently poison a cell's output or the current analysis.
5. Check that tests work by breaking the code on purpose and confirming that they fail. This prevents tests whose conditions are accidentally always true from letting errors silently propagate through the rest of the program.
6. Keep logic inside functions and use pyflakes to check for misspelled variables.
7. Test on a case whose answer is known by hand.