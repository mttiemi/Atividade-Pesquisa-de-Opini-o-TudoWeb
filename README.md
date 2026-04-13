excelente_count = 0
ruim_count = 0

total_entrevistados = 10

print("--- Início da Pesquisa de Satisfação TudoWeb ---")

for i in range(1, total_entrevistados + 1):
    print(f"\nEntrevistado nº {i}")
    nome = input("Digite seu nome: ")
    idade = int(input("Digite sua idade: "))

    print("Opiniões: 1-EXCELENTE | 2-BOM | 3-RUIM")
    opiniao = int(input("Sua opinião (digite o número): "))

    if opiniao == 1:
        excelente_count += 1
    elif opiniao == 3:
        ruim_count += 1
        
print("\n" + "="*30)
print("RESULTADO FINAL DA PESQUISA")
print("="*30)
print(f"Total de respostas EXCELENTE: {excelente_count}")
print(f"Total de respostas RUIM: {ruim_count}")
