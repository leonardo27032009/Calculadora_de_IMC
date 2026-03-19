# 📱 Calculadora de IMC

## 📌 Descrição do Projeto

Este projeto consiste em um aplicativo Android desenvolvido em **Kotlin com Jetpack Compose**, com o objetivo de calcular o **Índice de Massa Corporal (IMC)** de forma simples e intuitiva.

O usuário informa seu **peso (kg)** e **altura (m)**, e o aplicativo retorna:
- O valor do IMC calculado
- A classificação correspondente (ex: peso normal, sobrepeso, etc.)

A interface foi construída utilizando **Componentes do Material 3**, proporcionando um visual moderno e responsivo.

---

## 🚀 Funcionalidades

- Entrada de dados (peso e altura)
- Validação de dados inseridos
- Cálculo automático do IMC
- Exibição do resultado formatado (2 casas decimais)
- Classificação do IMC conforme padrões de saúde
- Interface centralizada e responsiva

---

## 🛠️ Alterações Realizadas

- Implementação de interface utilizando **Jetpack Compose**
- Uso de `Column` para organização vertical dos elementos
- Utilização de `OutlinedTextField` para entrada de dados
- Implementação de botão com `Button` para ação de cálculo
- Uso de `remember` e `mutableStateOf` para gerenciamento de estado
- Validação de entrada com `toDoubleOrNull()`
- Tratamento de vírgula e ponto na entrada (`replace(",", ".")`)
- Exibição condicional de resultados
- Classificação do IMC utilizando estrutura `when`
- Uso de `Scaffold` para estrutura base da tela
- Aplicação de espaçamentos com `Spacer`
- Uso de `MaterialTheme` para cores e estilos

---

## 🧪 Fórmula Utilizada

IMC = peso / (altura²)

---

## 📊 Classificação do IMC

| IMC | Classificação |
|-----|-------------|
| < 18.5 | Abaixo do peso |
| 18.5 – 24.9 | Peso normal |
| 25 – 29.9 | Sobrepeso |
| 30 – 34.9 | Obesidade Grau I |
| 35 – 39.9 | Obesidade Grau II |
| ≥ 40 | Obesidade Grau III |

---

## 💻 Tecnologias Utilizadas

- **Kotlin**
- **Jetpack Compose**
- **Material 3**
- **Android Studio**

### 📦 Versões (baseadas no padrão atual do projeto)
- Kotlin: 1.9+
- Compose: 1.5+
- Material3: 1.1+

---

