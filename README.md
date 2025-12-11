# 🧠 IARA-AI — Dataset e Notebook do Modelo de Reconhecimento de Gestos

O modelo da IARA interpreta gestos em Libras analisando landmarks do corpo e das mãos, transformando cada movimento em um vetor numérico. Ele então compara esse vetor com exemplos previamente registrados e identifica o gesto mais semelhante, permitindo um reconhecimento rápido e leve.


---

## 📌 Conteúdo do Repositório

```
IARA-AI/
│
├── dataset/
│   └── dataset.csv        # Landmarks processados e rotulados
│
├── notebook/
│   └── iara_ia_v0_0_2.ipynb   # Notebook completo do modelo
│
└── README.md
```

---

## 🧠 O Modelo

O modelo da IARA é baseado em um pipeline de visão computacional que utiliza **landmarks corporais e das mãos** para reconhecer gestos de Libras.  
Esses pontos são extraídos por meio do **MediaPipe**, formando um vetor tridimensional que representa a pose em cada frame.

### 🧩 Componentes principais do modelo

- **Extração de Landmarks**: captura de posições tridimensionais do corpo e das mãos.
- **Padronização e Normalização**: garante que gestos de pessoas diferentes possam ser comparados corretamente.
- **Representação Vetorial**: cada gesto é convertido em um vetor contínuo de coordenadas.
- **Comparação por Distância Euclidiana**: identifica o gesto mais próximo dentro do dataset.
- **K-Vizinhos Mais Próximos (KNN Customizado)**: combina as três poses mais semelhantes para definir o gesto final.
- **Métrica de Confiança**: calculada a partir das distâncias médias dos vizinhos mais próximos.

### 🧮 Exemplo de cálculo central do modelo

```python
distancia = np.linalg.norm(P1 - P2)
```

---

## 🎯 Finalidade

Este repositório serve como base técnica para:

- compreender como o modelo foi construído,
- visualizar o dataset de landmarks,
- estudar o funcionamento interno da IA,
- experimentar melhorias ou ajustes no algoritmo.

Ele **não** contém interface, backend ou versão web — apenas o núcleo de IA utilizado para reconhecimento gestual.

---

## 🚀 MVP da Plataforma

Se você quiser ver a aplicação funcionando na prática, o MVP está disponível aqui:

👉 **https://github.com/williamdev20/iara-web**
