

# Kit de inicio de Mintlify

Utiliza el kit de inicio para desple tus documentos y dejarlos listos para personalizar.

Haz clic en el botón verde **Use this template** en la parte superior de este repositorio para copiar el kit de inicio de Mintlify. El kit de inicio contiene ejemplos con

- Páginas de guía
- Navegación
- Personalizaciones
- Páginas de referencia de la API
- Uso de componentes populares

**[Sigue la guía de inicio rápido completa](https://starter.mintlify.com/quickstart)**

## Desarrollo

Instala la [CLI de Mintlify](https://www.npmjs.com/package/mint) para previsualizar los cambios en tu documentación localmente. Para instalar, usa el siguiente comando:

```
npm i -g mint
```

Ejecuta el siguiente comando en la raíz de tu documentación, donde se encuentra tu `docs.json`:

```
mint dev
```

Visualiza tu vista previa local en `http://localhost:3000`.

## Publicar cambios

Instala nuestra aplicación de GitHub desde tu [panel de control](https://dashboard.mintlify.com/settings/organization/github-app) para propagar los cambios desde tu repositorio a tu implementación. Los cambios se despliegan a producción automáticamente después de hacer push a la rama predeterminada.

## ¿Necesitas ayuda?

### Solución de problemas

- Si tu entorno de desarrollo no está en ejecución: Ejecuta `mint update` para asegurarte de tener la versión más reciente de la CLI.
- Si una página carga como 404: Asegúrate de estar ejecutándote en una carpeta con un `docs.json` válido.

### Recursos
- [Documentación de Mintlify](https://mintlify.com/docs)
