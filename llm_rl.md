# LLM-era Reinforcement Learning

---

# GRPO

GRPO is a variant of proximal policy optimization (PPO) introduced by Deepseek (Shao et al. 2024) in the context of their DeepSeekMath 7B model.

Recall that PPO employs the following policy objective

$$\mathcal{J}^{PPO}(\theta) = \mathbb{E}_t\!\left[\min\!\Bigl(r_t(\theta) A_t,\;\; \mathrm{clip}(r_t(\theta),\, 1-\epsilon,\, 1+\epsilon)\, A_t\Bigr)\right],$$

The formulation for $A_t$ requires a value model $V_\phi$. The main practical issue is that holding both $\pi_\theta$ (your LLM) and $V_\phi$ (often a model the same size as the LLM) increases memory demands dramatically and is often cumbersome to train jointly at LLM scale. Another wrinkle is that in sequence-level reward modeling, reward is often only assigned at the end of the sequence, which imposes an extremely noisy value training objective for tokens earlier in the sequence.

One of the reasons for a value model to begin with is that it reduces the variance of the advantage $A_t$. One key observation in the LLM context compared to the classical RL setting is that the policy is not learning from scratch.

GRPO starts with a $\pi_\theta$ that is already subject to SFT and often RLHF fine tuning, meaning that its early exploratory ability is already good enough to obtain solutions even under the long-horizon, sparse-reward system imposed by sequence-level objective.

## Formulation

For each prompt, sample a group of $G$ outputs $\{o_1, \ldots, o_G\}$ from $\pi_{\theta_{\text{old}}}$, score each one to get rewards $\mathbf{r} = (r_1, \ldots, r_G)$, and z-score within the group:

$$\tilde{r}_i = \frac{r_i - \text{mean}(\mathbf{r})}{\text{std}(\mathbf{r})}$$

For outcome supervision, the advantage at every token of $o_i$ is just $\hat{A}_{i,t} = \tilde{r}_i$. Plug this into a PPO-style clipped objective:

$$\mathcal{J}_{\text{GRPO}}(\theta) = \mathbb{E}\left[\frac{1}{G}\sum_{i=1}^{G} \frac{1}{|o_i|} \sum_{t=1}^{|o_i|} \min\left(\rho_{i,t} \hat{A}_{i,t},\ \text{clip}(\rho_{i,t}, 1-\varepsilon, 1+\varepsilon)\hat{A}_{i,t}\right) - \beta\, \text{KL}[\pi_\theta \| \pi_{\text{ref}}]\right]$$

where $\rho_t = \pi_\theta(o_t \mid q, o_{<t}) / \pi_{\theta_{\text{old}}}(o_t \mid q, o_{<t})$. The $\beta\,\text{KL}$ term is inherited by previous RL methods such as InstructGPT (Ouyang et al., 2022) and serves to constrain the model against finding degenerate solutions.

The KL is estimated using Schulman's unbiased low-variance estimator:

$$\text{KL}[\pi_\theta \| \pi_{\text{ref}}] = \frac{\pi_{\text{ref}}}{\pi_\theta} - \log \frac{\pi_{\text{ref}}}{\pi_\theta} - 1$$

### **Process-supervision variant.**

If you have a process reward model that scores each reasoning step rather than just the final answer, you assign each step a normalized reward $\tilde{r}_i^{\text{index}(j)}$ across the group, and the token-level advantage becomes the sum of normalized step rewards at or after that token:

$$\hat{A}_{i,t} = \sum_{\text{index}(j) \geq t} \tilde{r}_i^{\text{index}(j)}$$