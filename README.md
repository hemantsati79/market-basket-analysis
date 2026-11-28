# Market Basket Analysis

## Problem Statement
Is project me maine pata lagaya hai ki kaunse products aksar saath kharide jaate hain. Isse store ya online shop cross-selling badha sakta hai, jaise products ko paas-paas rakhna ya combo offers dena.

## Dataset
- Groceries dataset
- Total transactions: 9835
- Har transaction ek customer ki shopping basket hai

## Algorithms Used
- Apriori
- FP-Growth

## Steps Followed
1. Dataset load kiya aur har basket ko items ki list me convert kiya
2. EDA kiya (top 10 items, basket size)
3. Data ko True/False table me badla (TransactionEncoder)
4. Apriori se frequent itemsets nikale (min_support = 0.01)
5. Association rules banaye (min confidence = 0.2, lift > 1)
6. Graphs banaye: top items, frequent combinations, support vs confidence, network graph
7. FP-Growth chalakar Apriori ke result se compare kiya

## Important Terms
- Support: combination kitni baskets me aaya
- Confidence: A kharidne wale me se kitno ne B bhi kharida
- Lift: 1 se zyada ho to items sach me related hain

## Key Results
- Whole milk aur other vegetables sabse zyada bikne wale items me hain
- Sabse strong rule: citrus fruit + other vegetables -> root vegetables (lift 3.3)
- FP-Growth aur Apriori ne same itemsets diye

## Business Insights
1. Jo items aksar saath bikte hain unhe store me paas-paas rakho
2. Zyada lift wale items par combo offers do
3. Online store me "Frequently Bought Together" section lagao
4. Sabse zyada bikne wale items par discount dekar related items ki sale badhao

## Tools Used
Python, Pandas, mlxtend, Matplotlib, Seaborn, NetworkX, Google Colab

## Files
- `Market_Basket_Analysis.ipynb` : poora code aur output
