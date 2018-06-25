### Información

Behat es una herramienta que permite realizar test de aceptación de manera automática.

## Instalación

Dentro de la carpeta del proyecto, correr el siguiente comando: `composer require --dev behat/behat`
Comprobar que la instalación haya sido exitosa con `vendor/bin/behat -V`

## Uso

Para generar lo mínimo e indispensable para un Feature, utilizar el comando `vendor/bin/behat --init`
Escribir los pasos correspondientes dentro del archivo .feature que fue creado. Los pasos por ejemplo son:

    Feature: UNQBICAME

    Scenario: Cuando un Administrador Carga Un Aula
    Given: el numero del aula es 60 y el sector C piso 0
    When el Administrador ingresa la información
    Then el aula aparece cargada en la aplicación

Todo paso que tenga argumentos debe ser escrito a mano, por ejemplo el Given quedaría así:

    /**
     * @Given el numero del aula es :arg1 y el sector :arg2 piso :arg3
     */
    public function elNumeroDelAulaEsYElSectorPiso($arg1, $arg2, $arg3)
    {
        $this->numeroAula = $arg1;
        $this->nombreSector = $arg2;
        $this->pisoSector = $arg3;
    }

El resto puede ser generado automagicamente mediante el comando: `vendor/bin/behat --dry-run --append-snippets`

## Pruebas

Para realizar las pruebas automáticas de nuestros features, el comando que debemos utilizar por consola es `vendor/bin/behat`