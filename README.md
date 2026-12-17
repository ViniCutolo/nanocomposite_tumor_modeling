<p align="center">
 <img width="1050" height="150" alt="Banner README - nanocomposite_model" src="https://github.com/user-attachments/assets/f65ce57f-56ae-47dd-9cbb-db0165c7c0e1" />
</p>

<h3 align="center">Projeto da disciplina de Equações Diferenciais | Ilum Escola de Ciência (CNPEM)</h3>

---

### **Descrição**

Este repositório contém a modelagem matemática, as simulações numéricas e o artigo científico referentes à dinâmica de interação entre **nanocompósitos funcionalizados** e **células tumorais** por meio de sistemas de equações diferenciais ordinárias (EDOs) acopladas e não lineares.

O modelo descreve a evolução temporal de cinco compartimentos principais — nanocompósito livre ($N$), população tumoral ($T$), complexo específico nanocompósito–tumor ($C_{nt}$), complexo inespecífico nanocompósito–organismo ($C_{no}$) e população/defesa do organismo ($O$) — incorporando:
* **Lei da Ação das Massas** para formação e desassociação reversível dos complexos específico e geral;
* **Depuração e degradação/internalização** de primeira ordem do nanocompósito livre e dos complexos formados;
* **Limitação logística** (capacidade de suporte tecidual e sistêmica $T_{\text{lim}}$ e $O_{\text{lim}}$);
* **Saturação hiperbólica (Michaelis–Menten / Holling Tipo II)** para citotoxicidade, toxicidade colateral, resistência celular e escape imunológico tumoral;
* **Simulações numéricas em Python** (`SciPy` / `RK45` com eventos de parada) para regimes de **dose única** e **doses recorrentes** em intervalos regulares.

---

#### **Estrutura**

```text
nanocomposite_tumor_modeling/
├── Math_model_test.ipynb          # Notebook principal com as simulações numéricas (modelos original, limitado, resistivo e doses recorrentes)
├── introducao_fundamentacao.tex   # Texto em LaTeX do artigo (Introdução, Problemática e Fundamentação Teórica)
├── referencias.bib                # Base bibliográfica em formato BibTeX (padrão ABNT)
└── README.md                      # Documentação geral do repositório

---

## **Professor Orientador**

<div align="center">
<table>
<td align="center">
<a href="https://github.com/viniciuswasques">
<img src="https://avatars.githubusercontent.com/u/271505502?v=4" width="100px;" alt="Photo of Vinícius W." style="border-radius:100%;"/><br>
<b>Vinícius Francisco Wasques</b>
</a>
</td>
</table>

Doutorado: Matemática Aplicada (Unicamp). Área de atuação: Equações Diferenciais, Teoria de Conjuntos Fuzzy e Biomatemática.

---

## **Autoria**

<div align="center">
<table>
<td align="center">
<a href="https://github.com/ViniCutolo">
<img src="https://avatars.githubusercontent.com/u/271505502?v=4" width="100px;" alt="Photo of Vinícius" style="border-radius:100%;"/><br>
<b>Vinícius M. de Marque Cutolo</b>
</a>
</td>
<td>
<td align="center">
<a href=https://github.com/liliarakawa>
<img src="https://avatars.githubusercontent.com/u/90717547?v=4" width="100px;" alt="Photo of Angelica" style="border-radius:100%;"/><br>
<b>Angelica Aracava Lopes</b>
</a>
</td>
</table>
 
Estudantes da 5º turma da Ilum Escola de Ciência, atualmente no 3º semestre da graduação em Bacharelado em Ciência, Tecnologia e Inovação.

---

## **Referências**

[1] William E. Boyce e Richard C. DiPrima. Elementary Differential Equations and Boundary
Value Problems. 10ª ed. John Wiley & Sons, 2012.

[2] Faryad Darabi Sahneh, Caterina Scoglio e Jim Riviere. “Dynamics of Nanoparticle-Protein
Corona Complex Formation: Analytical Results from Population Balance Equations”. Em:
PLoS ONE 8.5 (2013), e64690. doi: 10.1371/journal.pone.0064690.

[3] Daniele Dell’Orco, Martin Lundqvist, Cecilia Oslakovic, Tommy Cedervall e Sara Linse.
“Modeling the Time Evolution of the Nanoparticle-Protein Corona in a Body Fluid”. Em:
PLoS ONE 5.6 (2010), e10949. doi: 10.1371/journal.pone.0010949.

[4] Prashant Dogra, Joseph D. Butner, Yao-Li Chuang, Sergio Caserta, Shreya Goel, C. Jeffrey
Brinker, Vittorio Cristini e Zhihui Wang. “Mathematical modeling in cancer nanomedicine:
a review”. Em: Biomedical Microdevices 21.2 (2019), p. 40. doi: 10.1007/s10544-019-
0380-2.

[5] Edward C. Hulme e Mike A. Trevethick. “Ligand binding assays at equilibrium: validation
and interpretation”. Em: British Journal of Pharmacology 161.6 (2010), pp. 1219–1237. doi:
10.1111/j.1476-5381.2009.00604.x.

[6] Thomas D. Pollard. “A Guide to Simple and Informative Binding Assays”. Em: Molecular
Biology of the Cell 21.23 (2010), pp. 4061–4067. doi: 10.1091/mbc.E10-08-0683.

[7] R. West et al. “A mathematical investigation into the uptake kinetics of nanoparticles in
vitro”. Em: PLoS ONE 16.7 (2021), e0254208. doi: 10.1371/journal.pone.0254208.
  
