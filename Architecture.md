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

The **RsSynd** block is responsible for calculating the syndrome of an input message. The syndrome is calculated for each root $\alpha^j$:

![](https://github.com/egorman44/Reed-Solomon/blob/main/images/reed_solomon-RsSynd.drawio.svg)

![](https://github.com/egorman44/Reed-Solomon/blob/main/images/reed_solomon-RsSyndPolyEval.drawio.svg)

RsSynd could be pipelined using syndPipeEn parameter. 


