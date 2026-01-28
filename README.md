# 1. Entrada de dados convertendo para FLOAT (números decimais)

peso = float(input("Digite seu peso em kg: "))
altura = float(input("Digite sua altura em m: "))

# 2. Cálculo do IMC

# Fórmula: Peso dividido pela Altura ao quadrado
# Em Python, usamos ** para potência
imc = peso / (altura ** 2)

# 3. Saída de dados

print(f"Seu IMC é: {imc}")
