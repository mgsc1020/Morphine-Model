### 2.2.1 In vitro / physico-chemical Data <a id="invitro-and-physico-chemical-data"></a>

A literature search was performed to collect available information on the physicochemical properties of morphine, morphine-6-glucuronide (M6G), and morphine-3-glucuronide (M3G). The information used in the model is summarized in the tables below.

**Morphine**

| **Parameter**   | **Unit** | **Value** | Source                                     | **Description**                                 |
| :-------------- | -------- | --------- | ------------------------------------------ | ----------------------------------------------- |
| MW              | g/mol    | 285.34    | [DrugBank](#main-references)               | Molecular weight                                |
| pK<sub>a</sub> (base) |    | 8.21      | [DrugBank](#main-references)               | Acid dissociation constant                      |
| logP            | Log Units | 0.9 / 0.89 | [Ernst 2010](#main-references) / [Avdeef 1996](#main-references) | Partition coefficient between octanol and water |
| Solubility (pH 7) | mg/l   | 149.0     | [Yalkowsky 1992](#main-references)         | Aqueous solubility                              |
| fu              | %        | 65        | [Olsen 1975](#main-references)             | Fraction unbound in plasma                      |

**Morphine-6-glucuronide (M6G)**

| **Parameter**   | **Unit** | **Value** | Source                                     | **Description**                                 |
| :-------------- | -------- | --------- | ------------------------------------------ | ----------------------------------------------- |
| MW              | g/mol    | 461.5     | [DrugBank](#main-references)               | Molecular weight                                |
| pK<sub>a</sub> (base) |    | 8.22      | [Eissing 2012](#main-references)           | Acid dissociation constant                      |
| logP            | Log Units | 0.79     | [Eissing 2012](#main-references)           | Partition coefficient between octanol and water |
| Solubility (pH 7) | mg/l   | 1.0       | Assumption                                 | Placeholder value as in model 2b ([Lehr 2026](#main-references)); not relevant for intravenous administration |
| fu              | %        | 83        | [Eissing 2012](#main-references)           | Fraction unbound in plasma                      |

**Morphine-3-glucuronide (M3G)**

| **Parameter**   | **Unit** | **Value** | Source                                     | **Description**                                 |
| :-------------- | -------- | --------- | ------------------------------------------ | ----------------------------------------------- |
| MW              | g/mol    | 461.46    | [PubChem](#main-references)                | Molecular weight                                |
| pK<sub>a</sub> (acid) |    | 2.83      | [Andersen 2003](#main-references)          | Acid dissociation constant                      |
| pK<sub>a</sub> (base) |    | 7.93      | [Kaufman 1975](#main-references)           | Acid dissociation constant                      |
| logP            | Log Units | -0.63    | [HMDB 2007](#main-references)                         | Partition coefficient between octanol and water (predicted, ALOGPS) |
| Solubility (pH 7) | g/l    | 9.06      | [HMDB 2007](#main-references)                         | Aqueous solubility (predicted, ALOGPS)          |
| fu              | %        | 85        | [Milne 1992](#main-references)             | Fraction unbound in plasma                      |

### 2.2.2 Clinical Data  <a id="clinical-data"></a>

A literature search was performed to collect available clinical data on morphine, M6G, and M3G plasma concentrations in healthy adults after intravenous administration of morphine or M6G. In total, eleven clinical studies were identified, six of which were used for model building. The morphine and M6G plasma concentrations of [Lötsch 2002](#main-references) had been used to develop model 2b of Schaefer et al. ([Morphine-M6G-Model repository](#main-references)), from which the organ permeabilities of morphine and M6G and the M6G tubular secretion were adopted (see [Section 2.3](#model-parameters-and-assumptions)). The morphine plasma concentrations of [Dershwitz 2000](#main-references), [Baillie 1989](#main-references), and [Hoskin 1989](#main-references) were used to identify the metabolic clearances of morphine. Of the six M3G plasma concentration datasets identified, two ([Säwe 1985](#main-references), [Crews 2001](#main-references)) were used to select the M3G distribution calculation methods. The remaining five studies, including the four other M3G datasets ([Westerling 1995](#main-references), [Osborne 1990](#main-references), [Ferslew 2015](#main-references), [Stuart-Harris 2000](#main-references)), were used for model verification. Although the Säwe et al. study was conducted in cancer patients rather than healthy volunteers, it was retained for model building because morphine and M3G pharmacokinetics observed in this population were in overall agreement with those observed in healthy volunteers.

#### 2.2.2.1 Model Building <a id="model-building"></a>

The following studies were used for model building (training data):

| Publication                 | Arm / Treatment / Information used for model building |
| :-------------------------- | :---------------------------------------------------- |
| [Dershwitz 2000](#main-references) | Healthy volunteers, 7-minute intravenous infusion of 6.62 mg morphine; morphine arterial plasma concentrations (identification of morphine clearances) |
| [Baillie 1989](#main-references) | Healthy young volunteers, 10-minute intravenous infusion of 7.52 mg morphine; morphine plasma concentrations (identification of morphine clearances) |
| [Hoskin 1989](#main-references) | Healthy volunteers, 2-minute intravenous infusion of 3.76 mg morphine; individual morphine plasma concentrations (identification of morphine clearances) |
| [Säwe 1985](#main-references) | Cancer patients, 2-minute intravenous infusion of 3.04 mg morphine; morphine and M3G plasma concentrations (selection of M3G distribution calculation methods) |
| [Crews 2001](#main-references) | Healthy volunteers (control arm, representative subject), 5-minute intravenous infusion of 7.52 mg morphine; morphine, M6G, and M3G plasma concentrations (selection of M3G distribution calculation methods) |
| [Lötsch 2002](#main-references) | Healthy volunteers, intravenous bolus of 5.64 mg morphine and intravenous bolus of 1 mg M6G; morphine and M6G plasma concentrations (development of model 2b of Schaefer et al.: organ permeabilities of morphine and M6G, M6G tubular secretion) |


#### 2.2.2.2 Model Verification <a id="model-verification"></a>

The following studies were used for model verification:

| Publication                 | Arm / Treatment / Information used for model verification |
| :-------------------------- | :---------------------------------------------------- |
| [Westerling 1995](#main-references) | Healthy volunteers, 20-minute intravenous infusion of 7.59 mg morphine; morphine, M6G, and M3G plasma concentrations |
| [Lötsch 1998](#main-references) | Healthy volunteers, weight-normalized intravenous bolus-plus-4h-infusion regimens of M6G (0.015+0.0288 to 0.044+0.088 mg/kg) and morphine (0.106+0.152 mg/kg), and a combined regimen (dosing regimens as described in [Lötsch 1997](#main-references)); morphine and M6G plasma concentrations |
| [Stuart-Harris 2000](#main-references) | Healthy volunteers, intravenous bolus of 5 mg morphine sulphate (simulated as 7.52 mg morphine)\*; morphine, M6G, and M3G plasma concentrations |
| [Osborne 1990](#main-references) | Healthy volunteers, intravenous bolus of 3.76 mg morphine; morphine, M6G, and M3G plasma concentrations |
| [Ferslew 2015](#main-references) | Healthy subjects (control arm), 5-minute intravenous infusion of 3.76 mg morphine; morphine and M3G plasma concentrations |

\*Plasma concentrations were reported standardized to a dose of 10 mg morphine sulphate for a 70 kg subject ([Stuart-Harris 2000](#main-references)), corresponding to 7.52 mg morphine.

Doses administered as morphine sulphate pentahydrate or morphine hydrochloride trihydrate were converted to morphine base. For [Säwe 1985](#main-references), the hydrate form of morphine hydrochloride was not reported, and the trihydrate was assumed.

Data limitations: In the individual data of [Hoskin 1989](#main-references), negative concentrations obtained by digitization at 8–12 h (subjects 2–6) were set to zero (below the assay limit of approximately 0.1 ng/ml; not shown on logarithmic scales).