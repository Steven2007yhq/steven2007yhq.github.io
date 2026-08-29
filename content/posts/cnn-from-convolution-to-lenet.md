---
title: "从滑动窗口到 LeNet：卷积神经网络入门"
date: 2026-08-25
lastmod: 2026-08-25
draft: false
author: "袁华卿 (Steve)"
description: "从局部性与权重共享出发，推导二维卷积的形状、多通道和池化，再用 PyTorch 搭建并训练 LeNet。"
tags: ["深度学习", "CNN", "LeNet", "PyTorch", "学习笔记"]
categories: ["学习笔记"]
math: true
---

如果把一张图片直接拉平成向量再交给多层感知机，模型会遇到两个问题：

1.  **空间关系消失了。** 原本相邻的像素在向量里只剩下一个下标，模型并不知道“邻近”有什么特殊意义。
2.  **参数数量迅速膨胀。** 一张百万像素的图片连接到 1000 个隐藏单元，仅一层就需要约十亿个权重。

卷积神经网络（Convolutional Neural Network，CNN）的关键不是“多加一种层”，而是把图像的结构写进模型： 局部像素更可能共同组成纹理或轮廓，同一种特征也可能出现在图片的任何位置。

这篇笔记沿着一条完整路线展开：

> 局部性与权重共享 → 二维互相关 → 填充与步幅 → 多通道 → 汇聚 → LeNet

## 1. 卷积为什么适合图像

### 1.1 局部性：先看一小块

识别一条边缘通常不需要同时观察整张图片。卷积层让一个输出位置只连接输入中的一个局部窗口，这个窗口也叫**感受野**。

在网络较浅的位置，小窗口可以学习边缘、角点和纹理；层数加深后，多个局部特征继续组合，感受野逐渐扩大，最终形成物体级别的表示。

### 1.2 权重共享：同一个检测器到处使用

如果一条竖直边缘从图片左侧移动到右侧，它仍然是一条竖直边缘。卷积层因此让同一个卷积核扫描所有空间位置，而不是为每个位置学习一套独立参数。

例如，一个输入通道数为 3、输出通道数为 64 的 $3 \times 3$ 卷积层，包含的参数量为

\[ 64 \times (3 \times 3 \times 3 + 1) = 1792. \]

这里最后的 $1$ 是每个输出通道的偏置。只要通道数和卷积核大小不变，参数量就与图片的高度、宽度无关。

### 1.3 “平移不变”还是“平移等变”

这两个词经常混用，但含义不同：

*   **平移等变（equivariance）**：输入移动，输出特征图也以相同方式移动。步幅为 1 的卷积主要具有这个性质。
*   **平移不变（invariance）**：输入发生小幅移动，最终预测基本不变。汇聚、下采样和全局聚合会逐步增强这种不敏感性。

所以更准确的说法是：卷积负责在不同位置复用检测器，网络后部再把“检测到了什么”汇总成最终判断。

## 2. 卷积层实际算的是什么

深度学习框架中的“卷积”通常没有翻转卷积核，严格来说执行的是**互相关**（cross-correlation）。对二维单通道输入 $X$ 和卷积核 $K$，输出为

\[ Y_{i,j}=b+\sum_{a=0}^{k_h-1}\sum_{b'=0}^{k_w-1} X_{i+a,j+b'}K_{a,b'}. \]

为避免与偏置 $b$ 混淆，横向核下标写成了 $b'$。计算过程就是：取出与卷积核同样大小的输入窗口，逐元素相乘，再把结果相加。

![二维互相关：卷积核在输入上滑动并生成特征图](/images/posts/cnn/convolution-window.svg)

下面用最直接的循环实现一次二维互相关：

```python
import torch

def corr2d(X: torch.Tensor, K: torch.Tensor) -> torch.Tensor:
    """计算二维单通道互相关。"""
    k_h, k_w = K.shape
    out_h = X.shape[0] - k_h + 1
    out_w = X.shape[1] - k_w + 1
    Y = X.new_zeros((out_h, out_w))

    for i in range(out_h):
        for j in range(out_w):
            window = X[i:i + k_h, j:j + k_w]
            Y[i, j] = (window * K).sum()
    return Y

X = torch.tensor([
    [1.0, 2.0, 0.0],
    [0.0, 1.0, 3.0],
    [2.0, 2.0, 1.0],
])
K = torch.tensor([
    [ 1.0, 0.0],
    [-1.0, 1.0],
])

print(corr2d(X, K))
# tensor([[2., 4.],
#         [0., 0.]])
```

严格卷积会先把核在水平和垂直方向翻转，互相关则直接使用原核。对神经网络来说，这个差异通常不影响表达能力：核本来就是通过反向传播学习的，模型可以学到所需的方向。因此，业界仍习惯把 `Conv2d` 称为卷积层。

### 卷积核不必手工设计

像 $\[1,-1\]$ 这样的核可以检测水平方向上的亮度突变，但真实任务需要大量更复杂的特征。训练时，卷积核与全连接层权重一样参与自动微分：先计算预测与目标的损失，再用梯度下降更新核中的每一个值。

这也是 CNN 的核心能力：我们只规定“局部连接、权重共享”的结构，不预先规定每个核必须检测什么。

## 3. 用填充和步幅控制形状

设输入空间大小为 $H \times W$，卷积核为 $k_h \times k_w$，每一侧的填充为 $p_h$ 和 $p_w$，步幅为 $s_h$ 和 $s_w$。不考虑空洞卷积时，输出大小为

\[ H_{out}=\left\lfloor\frac{H+2p_h-k_h}{s_h}\right\rfloor+1, \qquad W_{out}=\left\lfloor\frac{W+2p_w-k_w}{s_w}\right\rfloor+1. \]

注意，这里的 $p_h$、$p_w$ 指**单侧**填充，和 PyTorch 的 `padding` 参数一致；有些教材公式使用两侧填充总量，代入前要先确认定义。

### 3.1 填充（padding）

不填充时，每做一次卷积，特征图就会缩小，边界像素参与计算的次数也少于中心像素。最常见的做法是在四周补零。

当卷积核边长为奇数、步幅为 1 时，设置

\[ p_h=\frac{k_h-1}{2}, \qquad p_w=\frac{k_w-1}{2} \]

即可保持输入输出的高度和宽度相同，这通常称为 `same` 卷积。例如，$5 \times 5$ 卷积设置 `padding=2`。

### 3.2 步幅（stride）

步幅决定窗口每次移动多少格。步幅为 2 时，输出高度和宽度通常约减半，计算量也随之下降；代价是跳过了部分空间位置，细节可能丢失。

```python
from torch import nn

x = torch.randn(8, 3, 32, 32)  # N, C, H, W
conv = nn.Conv2d(
    in_channels=3,
    out_channels=16,
    kernel_size=3,
    padding=1,
    stride=2,
)

print(conv(x).shape)  # torch.Size([8, 16, 16, 16])
```

看到网络结构时，先算形状再看参数，是排查 CNN 错误最快的方法之一。

## 4. 从灰度图到多通道

真实张量通常带有批量和通道两个额外维度。PyTorch 的默认布局是：

```text
输入 X:  (N, C_in,  H,     W)
卷积核:  (C_out, C_in, k_h, k_w)
输出 Y:  (N, C_out, H_out, W_out)
```

### 4.1 多输入通道

RGB 图片有红、绿、蓝 3 个输入通道。为了生成某个输出通道，卷积层会分别计算每个输入通道与对应核切片的互相关，再把所有结果相加：

\[ Y_{o,i,j}=b_o+\sum_{c=1}^{C_{in}} \sum_a\sum_{b'}X_{c,i+a,j+b'}K_{o,c,a,b'}. \]

因此，一个输出通道并不只看某一种颜色，而是可以学习跨通道的组合。

### 4.2 多输出通道

每个输出通道都有一组独立的卷积核，可以对不同模式产生响应。浅层通道可能偏向方向不同的边缘与颜色变化；深层通道则由前面的特征共同组合而来，很难再用单一概念命名。

带偏置的普通二维卷积参数量为

\[ C_{out}(C_{in}k_hk_w+1). \]

### 4.3 $1 \times 1$ 卷积

$1 \times 1$ 卷积不观察相邻像素，它在每一个空间位置上单独混合通道。可以把它看成一层“在所有像素位置共享权重的全连接层”。它常用于：

*   改变通道数量；
*   在昂贵卷积前压缩通道；
*   组合已有特征，同时保持空间大小不变。

## 5. 汇聚：压缩空间信息

汇聚（pooling）也使用滑动窗口，但没有可学习参数：

*   **最大汇聚**保留窗口中的最大响应，强调“某个特征是否出现”；
*   **平均汇聚**保留窗口均值，更像平滑后降采样。

```python
x = torch.tensor([[[[
    0.0, 1.0, 2.0, 3.0,
], [
    4.0, 5.0, 6.0, 7.0,
], [
    8.0, 9.0, 10.0, 11.0,
], [
    12.0, 13.0, 14.0, 15.0,
]]]])

pool = nn.MaxPool2d(kernel_size=2, stride=2)
print(pool(x))
# tensor([[[[ 5.,  7.],
#           [13., 15.]]]])
```

与普通卷积不同，汇聚会在每个通道上独立执行，所以输入、输出通道数保持不变。它的形状计算与卷积相同，只需把卷积核大小换成汇聚窗口大小。

汇聚不是免费的：它能降低计算量、扩大后续单元的有效感受野，也会丢失精确位置信息。现代网络有时使用步幅卷积替代汇聚，让降采样过程本身也可以学习。

## 6. 感受野如何随深度扩大

一个 $3 \times 3$ 卷积层中的输出单元只直接观察 $3 \times 3$ 区域；再叠一层 $3 \times 3$ 卷积，第二层的一个单元就能间接看到第一层背后的 $5 \times 5$ 输入区域。

当步幅均为 1 且没有空洞时，连续 $L$ 个大小为 $k \times k$ 的卷积层，其理论感受野边长为

\[ r_L=1+L(k-1). \]

因此，堆叠小卷积核既能逐步扩大感受野，又能在层与层之间插入非线性。若中间加入步幅或汇聚，感受野扩张会更快。

## 7. 把组件组装起来：LeNet

LeNet 是早期成功应用的卷积神经网络之一。它先用两个卷积块提取空间特征，再展平并交给三个全连接层完成分类。

![LeNet 在 28×28 单通道输入上的数据流与张量形状](/images/posts/cnn/lenet-pipeline.svg)

以 $28 \times 28$ 灰度图为输入，形状变化如下：

层

关键配置

输出形状（不含批量维）

输入

灰度图

$1 \times 28 \times 28$

卷积 1

$5 \times 5$，6 通道，padding 2

$6 \times 28 \times 28$

平均汇聚 1

$2 \times 2$，stride 2

$6 \times 14 \times 14$

卷积 2

$5 \times 5$，16 通道

$16 \times 10 \times 10$

平均汇聚 2

$2 \times 2$，stride 2

$16 \times 5 \times 5$

展平

$16 \times 5 \times 5$

$400$

全连接

$400 \to 120 \to 84 \to 10$

$10$

### 7.1 PyTorch 实现

下面保留 LeNet 的经典搭配：Sigmoid 激活和平均汇聚。

```python
import torch
from torch import nn

class LeNet(nn.Module):
    def __init__(self, num_classes: int = 10):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(1, 6, kernel_size=5, padding=2),
            nn.Sigmoid(),
            nn.AvgPool2d(kernel_size=2, stride=2),
            nn.Conv2d(6, 16, kernel_size=5),
            nn.Sigmoid(),
            nn.AvgPool2d(kernel_size=2, stride=2),
        )
        self.classifier = nn.Sequential(
            nn.Flatten(),
            nn.Linear(16 * 5 * 5, 120),
            nn.Sigmoid(),
            nn.Linear(120, 84),
            nn.Sigmoid(),
            nn.Linear(84, num_classes),
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = self.features(x)
        return self.classifier(x)

net = LeNet()
x = torch.randn(32, 1, 28, 28)
logits = net(x)
print(logits.shape)  # torch.Size([32, 10])
```

最后一层直接输出 logits，不需要手工添加 softmax。`nn.CrossEntropyLoss` 内部已经完成了 `log_softmax` 与负对数似然计算；提前 softmax 反而会让训练目标不匹配。

### 7.2 在 Fashion-MNIST 上训练

```python
from torch.utils.data import DataLoader
from torchvision import datasets, transforms

torch.manual_seed(42)
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

transform = transforms.ToTensor()
train_set = datasets.FashionMNIST(
    root="data", train=True, download=True, transform=transform
)
test_set = datasets.FashionMNIST(
    root="data", train=False, download=True, transform=transform
)

train_loader = DataLoader(
    train_set, batch_size=256, shuffle=True, num_workers=0
)
test_loader = DataLoader(
    test_set, batch_size=512, shuffle=False, num_workers=0
)

net = LeNet().to(device)

def init_weights(module):
    if isinstance(module, (nn.Conv2d, nn.Linear)):
        nn.init.xavier_uniform_(module.weight)
        if module.bias is not None:
            nn.init.zeros_(module.bias)

net.apply(init_weights)
loss_fn = nn.CrossEntropyLoss()
optimizer = torch.optim.SGD(net.parameters(), lr=0.9)

def evaluate(model, loader):
    model.eval()
    correct = total = 0
    with torch.inference_mode():
        for X, y in loader:
            X, y = X.to(device), y.to(device)
            correct += (model(X).argmax(dim=1) == y).sum().item()
            total += y.numel()
    return correct / total

for epoch in range(1, 11):
    net.train()
    loss_sum = correct = total = 0

    for X, y in train_loader:
        X, y = X.to(device), y.to(device)
        optimizer.zero_grad()
        logits = net(X)
        loss = loss_fn(logits, y)
        loss.backward()
        optimizer.step()

        loss_sum += loss.item() * y.numel()
        correct += (logits.argmax(dim=1) == y).sum().item()
        total += y.numel()

    test_acc = evaluate(net, test_loader)
    print(
        f"epoch {epoch:02d} | "
        f"loss {loss_sum / total:.4f} | "
        f"train acc {correct / total:.3f} | "
        f"test acc {test_acc:.3f}"
    )
```

运行结果会受硬件、PyTorch 版本和随机性影响，不必追求某一个固定数字。更值得观察的是：训练损失是否稳定下降，训练与测试准确率是否同步提高，以及两者差距是否不断扩大。

## 8. 三个最常见的实现错误

### 8.1 忘记批量和通道维

`nn.Conv2d` 默认接收 `(N, C, H, W)`。一张 $28 \times 28$ 灰度图也要整理成 `(1, 1, 28, 28)`，不能直接传二维矩阵。

### 8.2 展平维度写错

`nn.Linear(16 * 5 * 5, 120)` 中的 400 不是猜出来的，而是逐层计算后的结果。修改卷积核、填充或步幅后，必须同步修改全连接层；也可以使用 `nn.LazyLinear` 延迟推断输入维度。

### 8.3 训练和评估模式没有切换

LeNet 本身没有 Dropout 或 BatchNorm，所以影响不明显；但养成在训练时调用 `model.train()`、验证时调用 `model.eval()` 的习惯，可以避免迁移到现代网络后出现隐蔽问题。

## 9. 从 LeNet 走向现代 CNN

LeNet 已经包含了经典 CNN 的完整骨架：

> 卷积提取局部特征 → 非线性变换 → 下采样 → 增加通道 → 全连接分类

如果想做一个简单的现代化实验，可以逐项比较：

*   把 Sigmoid 换成 ReLU；
*   把平均汇聚换成最大汇聚；
*   增加卷积通道数；
*   用数据增强改善泛化；
*   用自适应平均汇聚替代固定的展平尺寸。

每次只改一个因素并记录参数量、训练速度与测试准确率，比一次堆上所有技巧更容易理解模型为什么变好。

## 小结

*   CNN 利用**局部连接**和**权重共享**保留图像结构，并显著减少参数量。
*   深度学习框架里的卷积通常实际执行互相关；卷积核由数据学习，因此不影响模型表达能力。
*   填充控制边界与尺寸，步幅负责下采样；先算清张量形状，再搭网络。
*   多输入通道会在通道维求和，多输出通道负责产生多组特征；$1 \times 1$ 卷积专门混合通道。
*   汇聚没有可学习参数，能压缩空间表示并降低模型对小位移的敏感性。
*   LeNet 把卷积、激活、汇聚和全连接串成了一个可训练的完整图像分类器。

## 参考与延伸

*   [《动手学深度学习》：卷积神经网络](https://zh.d2l.ai/chapter_convolutional-neural-networks/index.html)
*   [Gradient-Based Learning Applied to Document Recognition（LeCun 等，1998）](https://doi.org/10.1109/5.726791)
*   [PyTorch `Conv2d` 文档](https://pytorch.org/docs/stable/generated/torch.nn.Conv2d.html)

本文依据《动手学深度学习》PyTorch 版第六章的知识范围重新组织，推导、示例与示意图均为面向博客阅读的原创整理。
