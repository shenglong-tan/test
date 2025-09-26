graph TD
    subgraph "ISFFBLS (改进型松弛-模糊宽度学习系统)"
        A[输入数据 X] --> B{特征映射层<br/>Feature Mapping Layer};
        B --> C{生成特征节点 Z<br/>Generate Feature Nodes Z};
        B --> D{增强层<br/>Enhancement Layer};
        C --> E[将 Z 和 X 合并作为增强层输入<br/>Combine Z and X for Enhancement Layer Input];
        E --> F{生成增强节点 H<br/>Generate Enhancement Nodes H};

        subgraph "迭代优化框架 (Iterative Optimization Framework)"
            direction LR
            G[特征矩阵 A = [Z | H]] --> I[初始化模糊隶属度 U<br/>Initialize Fuzzy Memberships U];
            I --> J[初始化松弛因子 ξ<br/>Initialize Slack Factors ξ];
            J --> K((迭代开始<br/>Iteration Start));
            K --> L{根据 U 和 ξ 构建加权矩阵<br/>Construct Weighted Matrix from U and ξ};
            L --> M{求解加权最小二乘问题<br/>Solve Weighted Least Squares Problem};
            M --> N[更新输出权重 W<br/>Update Output Weights W];
            N --> O[计算决策值和分类结果<br/>Calculate Decision Values and Classification Results];
            O --> P{根据分类结果更新 U 和 ξ<br/>Update U and ξ based on Results};
            P --> Q{检查是否收敛？<br/>Check for Convergence?};
            Q -- 是 --> R((迭代结束<br/>Iteration End));
            Q -- 否 --> K;
        end
        G --> H(位置参数<br/>Position Parameters);
        H --> L;
        R --> S[获得最终输出权重 W*<br/>Obtain Final Output Weights W*];
        S --> T[输出结果 Y_pred<br/>Output Y_pred];
    end

    style K fill:#F9F,stroke:#333,stroke-width:2px;
    style Q fill:#F9F,stroke:#333,stroke-width:2px;
    style R fill:#9F9,stroke:#333,stroke-width:2px;
    style I,J fill:#DDD,stroke:#333;
    style L,M,N,O,P fill:#DDE,stroke:#333;

