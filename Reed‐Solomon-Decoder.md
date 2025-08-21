# Architecture

## RsBlock recovery

The RsBlockRecovery block is a top-level module responsible for recovering corrupted messages. It includes an instance of a Reed-Solomon decoder. The input message accumulates in a sQueue FIFO while the error positions and error values are being evaluated in parallel. Since the RsDecoder has some latency, the depth of the sQueue should be sufficient to compensate for this delay, ensuring synchronization between the error positions/values and the message. As soon as the error evaluation is completed, the logic starts reading out the message from the sQueue and correcting any detected errors.

![](https://github.com/egorman44/Reed-Solomon/blob/main/images/reed_solomon-RsBlockRecovery.drawio.svg)

## RsDecoder

**RsDecoder** is a **Reed-Solomon decoder block** that can restore a corrupted message if the number of corrupted symbols does not exceed `T_LEN`.  
It consists of **four blocks connected sequentially** to evaluate error positions and values. These blocks are:

1. **RsSynd** evaluates the **error syndrome**.  
2. **RsBmWrap** implements the **Berlekamp-Massey algorithm** to compute the **error locator polynomial**.  
3. **RsChien** performs a **Chien search** by substituting all possible roots into the error locator polynomial to find **error positions**.  
4. **RsForney** implements the **Forney algorithm** to calculate the **error values**.

![](https://github.com/egorman44/Reed-Solomon/blob/main/images/reed_solomon-RsTop.drawio.svg)

## RsSynd

The **RsSynd** block is responsible for calculating the syndrome of an input message. The input message, denoted as $r(x)$, can be represented as a polynomial of degree $N_{LEN}-1$:

$$r(x) = r_0 + r_1 x + r_2 x^2 + \dots + r_{N_{LEN}-1} x^{N_{LEN}-1}$$

This polynomial is a sum of the original encoded message polynomial, $U(x)$, and an error polynomial, $e(x)$:

$$r(x) = U(x) + e(x)$$

For encoding, we used a generator polynomial with roots that are consecutive elements: $\alpha^0, \alpha^1, \dots, \alpha^{2t-1}$. On the receiver side, we can substitute these same roots into the received message polynomial. If the message was transmitted without errors, the resulting syndrome should be zero.

The syndrome is calculated for each root $\alpha^j$:

$$S_j = r(\alpha^j) = U(\alpha^j) + e(\alpha^j)$$

![](https://github.com/egorman44/Reed-Solomon/blob/main/images/reed_solomon-RsSynd.drawio.svg)

Since the encoded message polynomial $U(x)$ is a multiple of the generator polynomial, $g(x)$, its roots are the same as $g(x)$'s roots. Therefore, $U(\alpha^j) = 0$.

This simplifies the syndrome equation to:

$$S_j = e(\alpha^j)$$

The calculated syndrome is a direct result of the error polynomial. If all syndromes $S_j$ are zero, it indicates that no errors occurred during transmission.

![](https://github.com/egorman44/Reed-Solomon/blob/main/images/reed_solomon-RsSyndPolyEval.drawio.svg)
