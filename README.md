```mermaid
graph TD
    A[多模态数据整合与预处理] --> B[多模态数据分析]
    B --> C[个体化干预方案推荐系统开发]
    
    subgraph A [数据整合与预处理]
        A1[SAED队列数据<br/>n=1600(1200 ASD+400 HC)]
        A2[多模态数据采集<br/>fMRI, 行为量表, 生物样本]
        A3[数据预处理<br/>fMRIPrep标准化流程, 行为数据标准化]
        A1 --> A2 --> A3
    end
    
    subgraph B [多模态数据分析]
        B1[脑-行为关联与分型建模]
        B2[分子网络与多组学整合]
        B3[干预机制与效果验证]
        
        B1_1[RCCA融合分析<br/>脑连接与行为特征]
        B1_2[高斯混合聚类<br/>ASD亚型识别]
        B1_1 --> B1_2
        
        B2_1[整合AHBA与BrainSpan数据]
        B2_2[PLS回归分析脑区基因表达]
        B2_3[PPI网络构建与功能富集分析]
        B2_1 --> B2_2 --> B2_3
        
        B3_1[横断面比较<br/>MANOVA/GLM分析]
        B3_2[纵向分析<br/>线性混合效应模型]
        B3_3[纵向中介分析<br/>干预-脑-行为路径]
        B3_1 --> B3_3
        B3_2 --> B3_3
    end
    
    subgraph C [推荐系统开发]
        C1[多模态特征-干预映射模型]
        C2[可解释AI技术集成<br/>SHAP值分析]
        C3[系统验证与部署<br/>k折交叉验证, 临床集成]
        C1 --> C2 --> C3
    end
    
    A3 --> B1_1
    A3 --> B2_1
    A3 --> B3_1
    A3 --> B3_2
    
    B1_2 --> C1
    B2_3 --> C1
    B3_3 --> C1
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#e8f5e9
    style B1_1 fill:#bbdefb
    style B1_2 fill:#bbdefb
    style B2_1 fill:#d1c4e9
    style B2_2 fill:#d1c4e9
    style B2_3 fill:#d1c4e9
    style B3_1 fill:#c8e6c9
    style B3_2 fill:#c8e6c9
    style B3_3 fill:#c8e6c9
```
