# ActionBarHeader 
Este componente despliga una baarra de acciones, comumnete se utilizar para colocar botones que realizan acciones globales.

### Propiedades

|Name|PropType|Description|
|---|---|---|
|hideQuickFilter|PropTypes.string| Inidica se se debe mostrar o ocultar la bsuqueda rapida
|quickSearchRef|PropTypes.Func|Devuelve la reerencia del input de la busqueda raída
|handleExpandContent|PropTypes.Func|Se usa para manejar el estado del hijo en el padre 

## Ejemplo

```javascript
    import {
        ActionBar,
        ActionBarHeader
    } from 'react-ui-lite'

    const FilterPanel = () => (
        <ActionBar>
            <ActionBarHeader>
                /* aqui los botones */
            </ActionBarHeader>
        </ActionBar>
    )

    export default FilterPanel
```