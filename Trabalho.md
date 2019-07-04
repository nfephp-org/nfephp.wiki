import cv2
import numpy as np

print('''-----------------------------------
|         Menu de escolha         |
-----------------------------------
| 1 - Imagem 1                    |
| 2 - Imagem 2                    |
-----------------------------------''')
escolha = input('LUni, Lua: ')
print('Aguarde')

def img1():
    imagemUni = cv2.imread("LUni.png")

    Logo = imagemUni[130:200, 260:370]
    cv2.imwrite("LogoUni.png", Logo)
    imagemUni[130:200, 70:180] = Logo

    cv2.imwrite("UniImagem.png", imagemUni)


def img2():
    imagemLua = cv2.imread("Lua.jpg")

    Lu = imagemLua[150:650, 250:500]
    cv2.imwrite("LuG.jpg", Lu)
    imagemLua[150:650, 70:320] = Lu

    cv2.imwrite("Luaimagem.jpg", imagemLua)


if escolha == "1":
    img1()
elif escolha == "2":
    img2()
else:
    print('Escolha invalida.')