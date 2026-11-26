# Structure-Conditional Minimum Bayes Risk Decoding

## MBR 

Runs $N$ output sentences from a LLM. 
Picks the one with the largest average score defined by an utility function. 

### Pros

1. Maximum A Posteriori (MAP) does not align with human preference, MBR is more aligned. 

### Cons 

1. Similarity metrics score the AI text against AI text, some are defined to score AI text against human text (BLEURT)
  1. **Out-of-Distribution (OOD) Reference**. Was trained to compare against a clean human text reference.
  2. **Metric Bias Amplification (Proxy Gaming)**. The LLM can find ways to exploit the metric, which will lead to outputs the humans don't prefer
2. It *"mashes"* different output formats. If we imagine $2$ clusters it will pick the average of the centroids if we take $L_2$ as a utility function. Also noted as *"compromise"* in the paper. 

## Dataset

MBR with structural metrics that cover:
- Different dialogue acts (e.g., answering directly vs. asking a clarifying question)   
- Different emotional tones (e.g., empathetic vs. neutral)
- Different response formats (e.g., a brief one-sentence reply, a paragraph, a numbered list, or a Markdown table)

### Evaluation 

#### Cluster Optimality

Run MBR solution on the input prompt $x$, and input prompt $x$ conditioned with input structure $s$.
Then compute accuracy on a test set by counting how many solutions from the unconditioned method resulted in the same ones with structure conditioning. 

> [!NOTE]
> Since the LLM's output will never be the same when using input $x$ and $(x, s)$, they decided to create a pool of $100$ candidates with $4$ categories, each with $25$ brief, $25$ paragraph, $25$ list, and $25$ table structures. Conditioning means only searching in the same category.

> [!CAUTION]
> This artificial split seems pretty dumb since true LLMs will be skewed to more paragraph structure.

> [!CAUTION]
> This metric is binary, meaning that if we have one very close predicted value of a certain method to the ground truth value, it will count as $0$. Same as a really far prediction. This is where [Cluster-Optimal Rank Coefficient](#cluster-optimal-rank-coefficient) comes into play to save the day!

#### Cluster-Optimal Rank Coefficient

For a cluster $C_s$, compute unconditional and conditional scores and sort them only in the same cluster, not against all $100$ candidates. 
Then you will have $2$ rank lists to which you can apply Spearman's Correlation Coefficient.

The CORC value is averaged against all clusters/categories so it essentially covers the problem from CO that it only measures one cluster.

### CO/CORC with BERTScore/BLEURT

They are both suboptimal ($36.3\%$ and $48.3\%$). This misalignment persists across dialogue acts, emotions, and response structures regardless of cluster granularity, demonstrating that standard utility functions have low sensitivity to structural uncertainty.

### Structure-Conditional MBR Decoding

#### Utility Cut-off

$$
u_{\text{cut}}(y, y') = 
\begin{cases} 
u(y, y') & \text{if } u(y, y') \ge \tau, \\
\delta & \text{otherwise}
\end{cases}
$$

Just a high pass filter. By zeroing out or flattening cross-structure scores, MBR stops rewarding "compromise" responses that sit halfway between two structural clusters, forcing it to pick the best candidate within the dominant structural mode.

#### Clustering

1. First cluster the outcome space using sequence embeddings.
2. Aggregate the utility function only the in a specific $C_i$ cluster. scoring candidates with references from the same cluster. 

$$u_{\text{cl}}(y, y') = \mathbb{1}\{C(y) = C(y')\} \times u(y, y') \times \mathbb{1}\{C(y) = C^*\}$$

1. $\mathbb{1}\{C(y) = C(y')\}$ — "No cross-cluster comparisons"
2. $u(y, y')$ — "Standard similarity score"
3. $\mathbf{1}\lbrace C(y) = C^{\ast} \rbrace$ — "Only the largest cluster can win": $C^{\ast}$

#### Structure Embeddings

1. Fine-tuned a sequence embedding model to take into account structure
2. Weight the utility function score on the cosine similarity between the outputs of the model

$u_{\text{emb}}(y, y') = u(y, y') \cdot \cos(\phi(y), \phi(y'))$

Jointly fine-tuning the sequence model on the structures gives best performance.

## Comments

1. They defined both the metrics and datasets used, smells fishy. 
2. CORC does not seem to correlate with CO. Could be because of different structures and cluster sizes, but authors did not talk about this...
3. The fine-tuned sequence embedder was fine-tuned on the same data with the same cluster split ($25$ pargraph, $25$ list, etc.). Although not a dataleak, this is not a serious test of out-of-distribution generalization, because the embedder was trained on the exact same synthetic generation distribution, fixed structural taxonomy, and artificial balanced cluster proportions (25 samples per category) used at test time