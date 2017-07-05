Welcome to the CognitiveServicesCMSESPOL wiki!

# Uso del app
se pueden enviar 20 peticiones por minute despues de es esto el servicio queda bloqueado.

# Conexión al API

actualmente se requieren dos variables: la "EmotionApiKey" contiene la llave al servicio esta programada para que que se renueve despues del 14 de Julio del 2017 y la "AuthenticationTokenEndpoint" que es la dirección a donde se envia la imagen, se encuentran en la clase Constant.

```csharp
public static readonly string EmotionApiKey = "40022ef2c1a54c7abdeb35f7e4a11043";

public static readonly string AuthenticationTokenEndpoint = "https://westus.api.cognitive.microsoft.com/emotion/v1.0/recognize?";
```