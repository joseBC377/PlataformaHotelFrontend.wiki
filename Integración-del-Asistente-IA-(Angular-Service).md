# Documentación del Servicio de Chatbot (Frontend)

El servicio de chatbot se encarga de gestionar la comunicación entre la interfaz de usuario y la API del backend de inteligencia artificial [cite: 12]. Está implementado como un servicio inyectable en Angular (`ChatbotService`) ubicado en la capa de servicios principales (`core/services/chatbot.ts`) [cite: 11, 12].

## 1. Configuración e Inyección

El servicio utiliza la URL base de la configuración ambiental del proyecto combinada con el prefijo `/ai` para enrutar las peticiones al servidor.

- **Ruta del archivo:** `src/app/core/services/chatbot.ts` [cite: 11, 12]
- **Decorador:** `@Injectable({ providedIn: 'root' })`

## 2. Métodos Principales

El servicio expone funcionalidades para interactuar tanto mediante texto plano como mediante notas de voz grabadas por el usuario [cite: 11, 12].

### `enviarTexto(mensaje: string)`

- **Propósito:** Envía la consulta escrita del usuario al backend [cite: 11, 12].
- **Formato de envío:** JSON conteniendo la propiedad `mensaje` [cite: 11, 12].
- **Endpoint:** `${this.apiUrl}/chat`
- **Retorno:** Un `Observable<ChatResponse>` con la respuesta generada.

### `enviarAudio(audioBlob: Blob)`

- **Propósito:** Permite el envío de interacciones basadas en voz convirtiendo el audio capturado en un archivo binario [cite: 11, 12].
- **Formato de envío:** `FormData` que empaqueta el archivo bajo la clave `'audio'` con el nombre de archivo predeterminado `'consulta.webm'`.
- **Endpoint:** `${this.apiUrl}/voice`
- **Retorno:** Un `Observable<ChatResponse>` que incluye la transcripción del audio y la respuesta del asistente.

## 3. Interfaces de Tipado (`ChatResponse`)

Para asegurar la tipificación estricta de los datos devueltos por el servidor, se define la siguiente interfaz:

```typescript
export interface ChatResponse {
  transcripcion?: string; // Opcional, útil cuando se procesa entrada por voz
  respuesta: string;      // Texto de respuesta emitido por el asistente de IA
}
```

[cite: 11]

---

## 4. Pruebas Unitarias

El servicio cuenta con una suite de pruebas unitarias configurada mediante `HttpClientTestingModule` para garantizar la correcta instanciación y el manejo adecuado de las peticiones HTTP [cite: 11]:

- **Ruta del archivo de pruebas:** `src/app/

> **Nota:** El contenido proporcionado termina de forma incompleta en la ruta del archivo de pruebas. Se ha conservado así para no inventar información que no fue incluida.
