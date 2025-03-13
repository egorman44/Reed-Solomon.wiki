# Architecture

## RsBlock recovery

The RsBlockRecovery block is a top-level module responsible for recovering corrupted messages. It includes an instance of a Reed-Solomon decoder. The input message accumulates in a sQueue FIFO while the error positions and error values are being evaluated in parallel. Since the RsDecoder has some latency, the depth of the sQueue should be sufficient to compensate for this delay, ensuring synchronization between the error positions/values and the message. As soon as the error evaluation is completed, the logic starts reading out the message from the sQueue and correcting any detected errors.

![](https://github.com/egorman44/Reed-Solomon/blob/main/images/reed_solomon-RsBlockRecovery.drawio.svg)