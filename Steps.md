# 领域步骤

实际上是对一个业务活动的问题分解和抽象，而且是基于业务而非技术的，[IDomainStep](https://github.com/funkygao/cp-ddd-framework/blob/master/dddplus-spec/src/main/java/io/github/dddplus/step/IDomainStep.java) 和 [IRevokableDomainStep](https://github.com/funkygao/cp-ddd-framework/blob/master/dddplus-spec/src/main/java/io/github/dddplus/step/IRevokableDomainStep.java)是落地到代码的体现。

DDDplus中，Step是可以被编排的步骤，在不同场景下需要的步骤和顺序可以不同，甚至步骤的编排是支持动态的。

## Demo

### 原始的业务PRD

![](https://github.com/funkygao/cp-ddd-framework/blob/master/doc/assets/img/steps.png)

### 业务梳理和抽象后

![](https://github.com/funkygao/cp-ddd-framework/blob/master/doc/assets/img/steps-solution.png)

### Explained

具体使用时，可以使用[Step](https://github.com/funkygao/cp-ddd-framework/blob/master/dddplus-runtime/src/main/java/io/github/dddplus/annotation/Step.java)的 `tags` 表达 `阶段`

## Notice

- Step本身不考虑(中间状态)持久化的问题，交给DDDplus使用者自行处理
- 回滚使用的机制是Sagas模式，best effort，需要更严格一致性的场景，研发可以自行实现

## Step vs Event Driven Architecture

下单场景，Step方式是把下单这个业务活动进行拆解，抽象成一些业务步骤。在EDA下，发出一个`下单`事件，EventHandler分别实现并绑定到这个事件就可以了，他们有什么区别？

### 相同点

- 都实现了开闭原则
- 但都面临粒度粗细的设计问题
- Step和EventHandler都是职责单一的执行
- 都能很好地反映业务流程图
- 他们都使得业务可视化成为可能
- EDA是靠事件反映逻辑，Step是靠activity反映逻辑，本质上区别不大
- Step虽然是类，但与EDA的EventHandler一样，本质上是 function

### 不同点

- Step的调试和排障更方便
   - 保留了调用栈关系
- Step更方便实现之间的依赖关系、顺序
   - 而EDA下事件的分发机制会很复杂，可能破坏它带来的收益
- Step，结合业务身份，很容易实现不同场景下的编排
- Step支持动态编排
- Step支持回滚
- EDA下，如何携带handler需要的数据，是比较纠结的设计
- EDA容易产生焦点分离、逻辑割裂问题，因为没有给出宏观视角
- EDA某个EventHandler处理删除了，和它有先后关系的其他handler怎么办，增加一个handler怎么办

### References

- [理想的应用框架](https://www.cnblogs.com/sskyy/p/4592353.html)
