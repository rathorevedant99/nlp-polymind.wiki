## 9th Mar
***
1. **Expert:** 
> - How will an expert remember the feedback that is given to it? For now, there is an expert.update method with the feedback but the feedback isn't used when generating the responses.
> - The output needs to be constrained either through prompting or any other method (idk what)
> - Saved model currently use model_id as an identifier. Ideally if we were to change anything in the LoRA config or model name, the saved model shouldn't be used. Need to figure out a better identification.
2. **Critic:**
> - The prompt needs to be refined more.
> - Line 45 critic.py: The identifier for expert should not be the index/counter i but the id of the expert class object. Logging is disturbed.
> - Should critic provide individual feedback to each expert or just an overall feedback to everyone?
3. **Debate:**
> - Sequential Debate is going to be shit slow. Need to parallelize this.
> - **METRICS TO BE MEASURED** Need to track through the rounds how this is improving. Also needs visualisation.
