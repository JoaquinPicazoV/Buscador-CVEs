# 🚀 Buscador de CVE con API de NVD

Breve descripción del proyecto:  
Esta es un proyecto construido con **React.js** que permite buscar CVEs mediante el uso de la API de NVD. Además de acceder al CVE, podría mostrar detalles relevantes para un pentester, como una breve descripción, severidad, vector de ataque CVSS, CWE asociado, detalles de ataque (medio de ataque, complejidad y si requiere privilegios), entre otros.

---

## 🔌 API Utilizada

Esta app utiliza la siguiente API:

- [CVE API from NVD (keywordSearch)](https://nvd.nist.gov/developers/vulnerabilities): Esta API tiene diferente formas de buscar un CVE modifcando los parámetros de la url de la petición. Por ejemplo, puede ser por nombre, id de CVE, tag, cvss metrics, cvss severity, cweid, etc.
En mi caso utilicé el método de keywordSearch, que el usuario ingresa una palabra y mostrará los CVE que en su descripción tengan escrita de forma exacta esa palabra.

---

## 🛠️ Instrucciones para correr la app

1. Clonar este repositorio
2. Abrir el proyecto en un IDE (por ejemplo: Visual Studio Code)
3. Ubicar la terminal CMD en la carpeta del proyecto y lanzarlo en el localhost usando "npm run dev" e ingresando al puerto localhost que se entrega al ejecutarlo.