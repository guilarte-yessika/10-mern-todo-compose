# Imagen base con Node.js en una distribución ligera Alpine
FROM node:22-alpine

# Directorio de trabajo dentro del contenedor
WORKDIR /app

# Copia los archivos de dependencias
COPY package*.json ./

# Instala las dependencias del proyecto
RUN npm install

# Copia el código fuente de la aplicación
COPY . .

# Expone el puerto utilizado por Express
EXPOSE 5000

# Comando de inicio de la aplicación
CMD ["npm", "start"]
