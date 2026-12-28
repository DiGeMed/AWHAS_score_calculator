# AWHAS: anthropometric indices and a measurement-only diabetes risk score for Indian adults

This repository contains the code accompanying the manuscript *“Anthropometric indices and a measurement-only risk score for diabetes screening in India: a nationally representative study with external validation”*.

**Nikita, Sreeshma Raj K, Safeer Khan, Kumardeep Chaudhary**  
CSIR-Institute of Genomics and Integrative Biology, New Delhi

The study compares nine anthropometric indices for diabetes in **635,673 adults aged 18–54 years** from India’s National Family Health Survey-5 (NFHS-5, 2019–21). It derives AWHAS, a logistic score based on age, weight, height, abdominal (waist) circumference and sex. The study evaluates the score in the Longitudinal Ageing Study in India (LASI, Wave 1) and NHANES 2017–2023.

## Online calculator

**[Open the AWHAS calculator and enter your measurements](https://digemed.github.io/AWHAS_testing/)** · [Calculator source](./index.html)

[![Open the AWHAS calculator. The preview shows an example for a 35-year-old man with an estimated probability of 2.9%.](./dashboard.svg?v=nfhs5-635673)](https://digemed.github.io/AWHAS_testing/)

## AWHAS equation

```text
AWHAS (log-odds) = −5.8183
                   + 0.0186 × weight (kg)
                   − 0.0229 × height (cm)
                   + 0.0296 × WC (cm)
                   + 0.0700 × age (years)
                   − 0.2580 × sex

Probability = 1 / (1 + e^(−AWHAS))
```

WC is waist circumference. Sex is coded as 0 for male and 1 for female.

## Intended use

The equations were derived in a cross-sectional survey of adults aged 18–54 years. They estimate the probability of prevalent diabetes in that population. They are intended for **research use only** and cannot be used as a diagnostic or screening test.
