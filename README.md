#Instalar primer paquete, en la terminar escribimos "pip install flash" (Para instalar componentes web)
#Crear métodos http que convierten una API en una API... 

from flask import Flask

app = Flask(__name__)

@app.route("/")  #Esto se le conoce como la ruta, desde el @ hasta el return
def saludo():
    return "En Flask, el método, por defecto responde a solicitudes GET"

@app.route("/ingles")
@app.route("/ingles/<nombre>")
def saludo_ingles(nombre="Karen"):
    return f"hello world";{nombre}

@app.route("/frances")
def saludo_frances():
    return "Bounjour le monde"

@app.route("/espanol")
def saludo_espanol():
    return "Hola mundo"

if __name__== "__main__":
    app.run(debug=True, host='0.0.0.0', port=53) #Microservicios en el debug=True agregamos el host


#Publicar esto en GitHub como PRO
#Primero debemos autenticarnos, escribimos en la terminal git add . y luego git status, luego git commit -m y un comentario entre comillas
#Luego git push origin main

