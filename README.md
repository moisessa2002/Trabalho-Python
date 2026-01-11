# Trabalho-Python
Aqui está um arquivo de um Sistema de Controle de Estoque de uma loja de eletronicos.

# SISTEMA DE CONTROLE DE ESTOQUE - LOJA DE ELETRÔNICOS 

import json
import os

# Nome do arquivo para salvar os dados
ARQUIVO_DB = 'estoque_eletronicos.json'

def carregar_dados():
    """Tenta ler o arquivo JSON; se não existir, inicia um dicionário novo."""
    if os.path.exists(ARQUIVO_DB):
        try:
            with open(ARQUIVO_DB, 'r', encoding='utf-8') as f:
                return json.load(f)
        except:
            return {"produtos": {}, "vendas": []}
    return {"produtos": {}, "vendas": []}

def salvar_dados(dados):
    """Grava as informações atuais no arquivo para persistência."""
    with open(ARQUIVO_DB, 'w', encoding='utf-8') as f:
        json.dump(dados, f, indent=4, ensure_ascii=False)

def main():
    # Carregamento inicial do banco de dados
    db = carregar_dados()
    estoque = db["produtos"]
    vendas = db["vendas"]
    
    while True:
        print("\n" + "="*45)
        print(f"{'MENU DE GERENCIAMENTO':^45}")
        print("="*45)
        print("1. Adicionar Novo Produto")
        print("2. Atualizar Preço/Qtd")
        print("3. Excluir do Sistema")
        print("4. Lista de Produtos")
        print("5. Registrar Venda")
        print("6. Relatórios e Alertas")
        print("7. Sair")
        print("="*45)
        
        opcao = input("Selecione a operação (1-7): ").strip()

        # 1. ADICIONAR
        if opcao == "1":
            nome = input("Nome do produto: ").strip()
            if nome in estoque:
                print(">> Aviso: Esse item já consta no sistema.")
            else:
                try:
                    p = float(input("Preço unitário: R$ "))
                    q = int(input("Qtd em estoque: "))
                    estoque[nome] = {"preco": p, "quantidade": q}
                    salvar_dados(db)
                    print(f">> {nome} adicionado com sucesso!")
                except ValueError:
                    print(">> Erro: Valores de preço ou quantidade inválidos.")

        # 2. ATUALIZAR
        elif opcao == "2":
            nome = input("Nome do item para atualizar: ").strip()
            if nome in estoque:
                try:
                    estoque[nome]["preco"] = float(input(f"Novo preço (Atual R$ {estoque[nome]['preco']}): "))
                    estoque[nome]["quantidade"] = int(input(f"Nova qtd (Atual {estoque[nome]['quantidade']} un): "))
                    salvar_dados(db)
                    print(">> Dados atualizados.")
                except ValueError:
                    print(">> Erro: Dados não numéricos.")
            else:
                print(">> Produto não encontrado.")

        # 3. EXCLUIR
        elif opcao == "3":
            nome = input("Qual item deseja remover? ").strip()
            if nome in estoque:
                confirma = input(f"Confirma a exclusão de '{nome}'? (s/n): ")
                if confirma.lower() == 's':
                    del estoque[nome]
                    salvar_dados(db)
                    print(">> Item removido.")
            else:
                print(">> Produto inexistente.")

        # 4. Lista de produtos (Comando solicitado)
        elif opcao == "4":
            print("\n" + "-"*50)
            print(f"{'PRODUTOS CADASTRADOS':^50}")
            print("-" * 50)
            if not estoque:
                print("Nenhum produto cadastrado no momento.")
            else:
                print(f"{'NOME':<25} | {'PREÇO':<12} | {'ESTOQUE'}")
                print("-" * 50)
                for item, info in estoque.items():
                    print(f"{item:<25} | R$ {info['preco']:>9.2f} | {info['quantidade']:>5} un")
            print("-" * 50)

        # 5. REGISTRAR VENDA
        elif opcao == "5":
            nome = input("Item vendido: ").strip()
            if nome in estoque:
                try:
                    q_venda = int(input(f"Quantidade (Disponível {estoque[nome]['quantidade']}): "))
                    if 0 < q_venda <= estoque[nome]['quantidade']:
                        estoque[nome]['quantidade'] -= q_venda
                        total = q_venda * estoque[nome]['preco']
                        vendas.append({"produto": nome, "qtd": q_venda, "total": total})
                        salvar_dados(db)
                        print(f">> Venda concluída: R$ {total:.2f}")
                    else:
                        print(">> Erro: Estoque insuficiente.")
                except ValueError:
                    print(">> Digite uma quantidade inteira.")
            else:
                print(">> Produto não localizado.")

        # 6. RELATÓRIOS E ALERTAS
        elif opcao == "6":
            print("\n[A] Alerta de Estoque Baixo | [B] Filtro de Preço")
            escolha = input("Opção: ").upper()
            if escolha == "A":
                print("\n--- ITENS COM POUCAS UNIDADES (< 5) ---")
                avisos = [n for n, i in estoque.items() if i['quantidade'] < 5]
                if avisos:
                    for a in avisos: print(f"- {a}: {estoque[a]['quantidade']} un.")
                else: print("Estoque em níveis normais.")
            elif escolha == "B":
                p_min = float(input("Valor mínimo: "))
                p_max = float(input("Valor máximo: "))
                print(f"\n--- BUSCA: R$ {p_min} até R$ {p_max} ---")
                for n, i in estoque.items():
                    if p_min <= i['preco'] <= p_max:
                        print(f"- {n}: R$ {i['preco']:.2f}")

        # 7. SAIR
        elif opcao == "7":
            print("Fechando sistema... Até logo!")
            break
        
        else:
            print(">> Opção inválida.")

if __name__ == "__main__":
    main()
