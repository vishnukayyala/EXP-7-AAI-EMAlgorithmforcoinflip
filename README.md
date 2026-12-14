# Exp:7 - Expectation–Maximization for the Two-Coin Flipping Experiment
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
```
# Output

<img width="422" height="377" alt="image" src="https://github.com/user-attachments/assets/3110fa87-ae63-4d9f-a37c-34d4037e36da" />


## Result 
Maximization for the Two-Coin Flipping Experiment is executed successfully .

