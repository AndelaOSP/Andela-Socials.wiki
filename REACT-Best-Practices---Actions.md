



# **Actions**
**1. Use bindActionCreators for dispatching actions**
Redux’s event dispatching system is the heart of its state management functionality. However, it can be tedious to pass down the dispatch function as a prop to every component that needs to dispatch an action.

Avoid this.

![image](https://lh6.googleusercontent.com/OkAqg-mvghz8JnkDSvy7VEWu02c71KOf_lnPove1Zul2YVNvEsumFpbJyp3IXUlo7KEdbCcTlrN4kTgPSgtQxXT6GCvTwZMAn73x7TiBz7SN5gpicl8IFvFsaLRQy3y3sr67JpED)

Avoid this.

![image](https://lh4.googleusercontent.com/4MLSMA0qfF_o22ks029raAF6JJs8D14KRaC7jvPtVmOfLmBANxBBLbhY8ogjokNYlsRq2fTO2GsgYYUibaRuCBdPibcPpq1fOxVBV5lYVzZ_Ae_I5JeCWxLp5EQHDW9WBxjDtRsL)

instead do this

![image](https://lh6.googleusercontent.com/lCjUGEfFrbTewSERvISeqK--pvnY6_Xc1xCHi-lAbmBvmcntNzN-M-gRSsM1jdgATYZhoFA656dXzEhgaYfe6O2viBcePt25l4436L3iHa0uVgNfncWuzKdFkxa_S7vBRuXMcXq4)

In the above code `filterTalentPoolDataBySkills` in `bindActionCreators` is available as `this.props.filterTalentPoolDataBySkills` to dispatch your action. It will make it easier to maintain the code for long run.
