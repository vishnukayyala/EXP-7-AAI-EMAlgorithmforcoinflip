# Exp:7 - Expectation–Maximization for the Two-Coin Flipping Experiment
## By: Dr N.SARAVANAN - Assistant Professor,AIML,SEC
This project implements the coin-flipping **Expectation–Maximization (EM)** example demonstrated in the supplied video. It estimates the probability of heads for two coins when the identity of the coin used in each experiment is unknown.

The implementation is intentionally a **mixture-of-coins model**, not a Hidden Markov Model (HMM). One hidden coin generates an entire experiment of ten tosses; the coin does not switch within that experiment.

## Experiment setup

There are two coins:

- **Coin A** with unknown head probability `theta_A`
- **Coin B** with unknown head probability `theta_B`

Five independent experiments are observed. Every experiment contains ten tosses, but the coin selected for that experiment is hidden.

| Experiment | Tosses | Heads | Tails |
| --- | --- | ---: | ---: |
| E1 | `H T T T H H T H T H` | 5 | 5 |
| E2 | `H H H H H T H H H H` | 9 | 1 |
| E3 | `H T H H H H H T H H` | 8 | 2 |
| E4 | `H T H T T T H H T T` | 4 | 6 |
| E5 | `T H H H T H H H T H` | 7 | 3 |

The initial estimates used in the video and in this program are:

```text
theta_A = 0.60
theta_B = 0.50
P(Coin A selected) = 0.50
P(Coin B selected) = 0.50
```

`theta_A` and `theta_B` are the values to be learned. For example, `theta_A = 0.60` means Coin A is currently estimated to produce heads 60% of the time.

## Why EM is needed

If we knew which coin created every experiment, estimating each coin would be simple: count its heads and divide by its total tosses.

However, the coin identity is hidden. EM solves this missing-information problem by alternating between:

1. **E-step:** estimate how likely each experiment came from Coin A or Coin B.
````````

            prob_a = (
                prior_a * likelihood_a
                / (prior_a * likelihood_a + prior_b * likelihood_b)
            )

            prob_b = 1 - prob_a

            expected_heads_a += prob_a * heads
            expected_tails_a += prob_a * tails

            expected_heads_b += prob_b * heads
            expected_tails_b += prob_b * tails

            if first_step:
                print(
                    f"E{i}: P(A|E) = {prob_a:.4f}, "
                    f"P(B|E) = {prob_b:.4f}"
                )

        new_theta_a = expected_heads_a / (
            expected_heads_a + expected_tails_a
        )

        new_theta_b = expected_heads_b / (
            expected_heads_b + expected_tails_b
        )

        if first_step:
            print("\n--- FIRST M-STEP ---")
            print(
                f"Coin A: Expected Heads = {expected_heads_a:.4f}, "
                f"Expected Tails = {expected_tails_a:.4f}"
            )
            print(
                f"Coin B: Expected Heads = {expected_heads_b:.4f}, "
                f"Expected Tails = {expected_tails_b:.4f}"
            )
            print(f"New Theta A = {new_theta_a:.4f}")
            print(f"New Theta B = {new_theta_b:.4f}")
            first_step = False

        if (
            abs(new_theta_a - theta_a) < tolerance
            and abs(new_theta_b - theta_b) < tolerance
        ):
            theta_a = new_theta_a
            theta_b = new_theta_b
            break

        theta_a = new_theta_a
        theta_b = new_theta_b

    print("\n--- CONVERGENCE REACHED ---")
    print(f"Algorithm converged after {iteration_count} iterations.")
    print(f"Final Theta A = {theta_a:.4f}")
    print(f"Final Theta B = {theta_b:.4f}")
    print(f"Coin A probability of Heads = {theta_a:.2f}")
    print(f"Coin B probability of Heads = {theta_b:.2f}")


if __name__ == "__main__":
    em_coin_flipping_converge()
`````````````````
## Output

<img width="422" height="377" alt="image" src="https://github.com/user-attachments/assets/3110fa87-ae63-4d9f-a37c-34d4037e36da" />


## Result 
Maximization for the Two-Coin Flipping Experiment is executed successfully .




1. **E-step:** estimate how likely each experiment came from Coin A or Coin B.
2. **M-step:** use those probabilities as fractional counts to update each coin’s probability of heads.
