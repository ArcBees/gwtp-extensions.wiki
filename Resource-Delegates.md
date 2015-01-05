This extension aims at making your resource interfaces (and annotations!) reusable by server implementations ([DRY principle](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself)). To achieve this, the extension will generate a delegate that will wrap the call to the resource and to `RestDispatch`.

## Setup
1. Follow the setup instruction for Rest-Dispatch [here](https://github.com/ArcBees/GWTP/wiki/Rest-Dispatch#setup).
1. Add the jar to your classpath. If you are using maven:
    ```xml
    <dependency>
        <groupId>com.gwtplatform.extensions</groupId>
        <artifactId>dispatch-rest-delegates</artifactId>
        <version>${gwtp.version}</version>
        <scope>provided</scope>
    </dependency>
    ```

1. Inherit the extension in your GWT module file:
    ```xml
    <inherits name="com.gwtplatform.dispatch.rest.delegates.ResourceDelegate"/>
    ```

## Usage
_TODO_

## Write unit tests
_TODO_

## Gotchas
_TODO_