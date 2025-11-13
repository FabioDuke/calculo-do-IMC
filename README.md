# calculo-do-IMC
import tkinter as tk
from tkinter import messagebox

def calcular_imc():
    try:
        altura = float(entry_altura.get())
        peso = float(entry_peso.get())

        if altura <= 0 or peso <= 0:
            raise ValueError

        altura_m = altura / 100
        imc = peso / (altura_m ** 2)

        if imc < 18.5:
            classificacao = "Abaixo do peso"
        elif imc < 24.9:
            classificacao = "Peso normal"
        elif imc < 29.9:
            classificacao = "Sobrepeso"
        else:
            classificacao = "Obesidade"

        resultado = f"IMC calculado: {imc:.2f}\nClassificação: {classificacao}"

        text_resultado.config(state="normal")
        text_resultado.delete(1.0, tk.END)
        text_resultado.insert(tk.END, resultado)
        text_resultado.config(state="disabled")

    except ValueError:
        messagebox.showerror("Erro", "Por favor, insira valores numéricos válidos para altura e peso.")

def reiniciar():
    entry_nome.delete(0, tk.END)
    entry_endereco.delete(0, tk.END)
    entry_altura.delete(0, tk.END)
    entry_peso.delete(0, tk.END)
    text_resultado.config(state="normal")
    text_resultado.delete(1.0, tk.END)
    text_resultado.config(state="disabled")

def sair():
    janela.destroy()

janela = tk.Tk()
janela.title("Cálculo de IMC - Índice de Massa Corporal")
janela.geometry("520x420")
janela.configure(bg="#e9f0f7")

tk.Label(janela, text="Cálculo do IMC", font=("Arial", 16, "bold"), bg="#e9f0f7").pack(pady=10)

frame = tk.Frame(janela, bg="#e9f0f7")
frame.pack(padx=20, pady=10, fill="x")

tk.Label(frame, text="Nome do Paciente:", bg="#e9f0f7").grid(row=0, column=0, sticky="w", pady=5)
entry_nome = tk.Entry(frame, width=40)
entry_nome.grid(row=0, column=1, pady=5)

tk.Label(frame, text="Endereço Completo:", bg="#e9f0f7").grid(row=1, column=0, sticky="w", pady=5)
entry_endereco = tk.Entry(frame, width=40)
entry_endereco.grid(row=1, column=1, pady=5)

tk.Label(frame, text="Altura (cm):", bg="#e9f0f7").grid(row=2, column=0, sticky="w", pady=5)
entry_altura = tk.Entry(frame, width=15)
entry_altura.grid(row=2, column=1, sticky="w", pady=5)

tk.Label(frame, text="Peso (kg):", bg="#e9f0f7").grid(row=3, column=0, sticky="w", pady=5)
entry_peso = tk.Entry(frame, width=15)
entry_peso.grid(row=3, column=1, sticky="w", pady=5)

tk.Label(janela, text="Resultado:", bg="#e9f0f7").pack(anchor="w", padx=25, pady=(10, 0))
text_resultado = tk.Text(janela, height=5, width=50, state="disabled", bg="#f5f5f5", relief="sunken")
text_resultado.pack(padx=25, pady=5)

frame_botoes = tk.Frame(janela, bg="#e9f0f7")
frame_botoes.pack(pady=15)

btn_calcular = tk.Button(frame_botoes, text="Calcular", width=12, command=calcular_imc, bg="#b0e0e6")
btn_calcular.grid(row=0, column=0, padx=10)

btn_reiniciar = tk.Button(frame_botoes, text="Reiniciar", width=12, command=reiniciar, bg="#f0e68c")
btn_reiniciar.grid(row=0, column=1, padx=10)

btn_sair = tk.Button(frame_botoes, text="Sair", width=12, command=sair, bg="#f08080")
btn_sair.grid(row=0, column=2, padx=10)

janela.mainloop()
