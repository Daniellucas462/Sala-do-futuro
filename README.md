#  Sala-do-futuro
Ajuda quem precisa
import wikipedia

#  Configurar Wikipedia em português
wikipedia.set_lang("pt")

#  Função para obter resumo de um tema
def obter_resumo(tema):
    try:
        resumo = wikipedia.summary(tema, sentences=3)
        return f"📖 Resumo de {tema}:\n{resumo}"
    except wikipedia.exceptions.DisambiguationError as e:
         return f"⚠️ O tema '{tema}' é ambíguo. Por favor, seja mais específico. Sugestões: {', '.join(e.options)}" 
    except wikipedia.exceptions.HTTPTimeoutError:
         return "⏳ Tempo de resposta excedido. Tente novamente mais tarde." 
    except Exception as e:
         return f"❌ Ocorreu um erro: {e}" 

#  Função para gerar redação
def gerar_redacao(tema):
    texto = (
        f"📖 Tema: {tema}\n\n"
         f"A sociedade atual enfrenta diversos desafios relacionados a '{tema}'. " 
         f"A compreensão desse assunto é fundamental para o desenvolvimento humano e social. " 
         f"A educação, o respeito e a cooperação são essenciais para resolver problemas e melhorar a vida das pessoas. " 
         f"Portanto, é necessário refletir e agir de forma consciente e responsável." 
    )
    return texto

# Menu principal
def menu():
    print("\n✨ Sala do Futuro - Conteúdo 8º ano - Volume 2 ✨")
     print("1 - História: Resumo de tema") 
     print("2 - Ciências: Resumo de tema") 
     print("3 - Língua Portuguesa: Gerar redação") 
    print("4 - Sair")

# Loop principal
while True:
    menu()
     opcao = input("Escolha uma opção: ") 

    if opcao == "1":
           print("\nTemas História: Revolução Industrial, Revolução Francesa, Independência do Brasil, Formação dos Estados Modernos")     print("\nTemas História: Revolução Industrial, Revolução Francesa, Independência do Brasil, Formação dos Estados Modernos")  
          tema = input("Digite o tema de História: ")     tema = input("Digite o tema de História: ") 
        print(obter_resumo(tema))

    elif opcao == "2":
          print("\nTemas Ciências: Corpo Humano, Células, Sistema Solar, Sustentabilidade")     print("\nTemas Ciências: Corpo Humano, Células, Sistema Solar, Sustentabilidade") 
          tema = input("Digite o tema de Ciências: ")     tema = input("Digite o tema de Ciências: ") 
        print(obter_resumo(tema))

    elif opcao == "3":
          tema = input("Digite o tema da redação: ")     tema = input("Digite o tema da redação: ") 
        print(gerar_redacao(tema))

    elif opcao == "4":
          print("👋 Saindo da Sala do Futuro...")     print("👋 Saindo da Sala do Futuro...") 
        break

    else:
          print("❌ Opção inválida. Tente novamente.")     print("❌ Opção inválida. Tente novamente.") 
