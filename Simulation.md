The response of LTI system can be calculated using the high-level `o_sim` parser or the low-level `f_` functions corresponding to each method.

# Simulation of LTI systems

Low-level functions:
* `f_LSIMP` computes the exact response of linear systems to piece-wise polynomial inputs. It implements the basic functionality of `lsim.m`, but with any hold order. It is particularly well-suited for computing the response to random excitation. 
* `f_LSIMH` computes the exact response of linear systems to complex exponential inputs, such as harmonic functions, decaying sines, exponential functions. Its accuracy is independent of time step.
