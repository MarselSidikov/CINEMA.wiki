# JavaFX

* Данная технология позволяет реализовывать GUI (графическая оболчка) для Desktop-приложений

## Компоненты системы

* Набор JavaFX-классов для GUI (кнопки, списки, таблицы и т.д.)
* Набор классов для JavaSide (логика приложения) - Application, FXMLLoader и т.д.
* FXML-файлы, файлы с разметкой для окон
* SceneBuilder - удобная программа для рисования GUI.
* JavaFX-plugin, позволяет создавать запускаемые проекты

## Архитектура JavaFX-проекта

Проект представляет собой обычный maven проект с подключенными зависимостями и настроенным плагином. (пример в приложении JavaFX Demo).
Плагин настраивается в pom.xml путем указания главного класса + вендора (разработчика).

```
<plugin>
                <groupId>com.zenjava</groupId>
                <artifactId>javafx-maven-plugin</artifactId>
                <version>8.8.3</version>
                <configuration>
                    <mainClass>ru.itis.app.Main</mainClass>
                    <vendor>ITIS</vendor>
                </configuration>
            </plugin>
```

В папке resources размещаются fxml-файлы окон.

Main-класс является наследником класса Application с переопределенным методом start для запуска JavaFX-приложения. (см. пример).

Каждое FXML-окно прикрепляется к классу-контроллеру, который позволяет описать логику работы окна.

Пусть у нас на окне есть компненты ListView, Button, TextField. Чтобы контроллер мог получить доступ к каждому из компонентов, компонентам назначаются id.

Далее, в SceneBuilder можно присвоить каждому компоненту его id.

В классе контроллере мы объявляем поля, соответствующие типам компонентов, а их имена - id компонентов. Ставим аннотацию @FXML над каждым таким полем.

Если мы объявим в контроллере метод initialize() и навесим над ним аннотацию @FXML, то этот метод будет запускаться всегда, когда окно будет создано. В этом методе мы можем назначить действия, например, кнопкам.

```
 buttonHello.setOnAction(event -> {
            RestTemplate template = new RestTemplate();
            List<HttpMessageConverter<?>> converters = new ArrayList<>();
            converters.add(new MappingJackson2HttpMessageConverter());
            template.setMessageConverters(converters);
            String count = countTextField.getText();
            CountriesResponse response = template.getForObject("https://api.vk.com/method/database.getCountries?count="
                            + count,
                    CountriesResponse.class);
            listViewCounties.getItems().clear();
            for (int i = 0; i < response.getResponse().size(); i++){
                listViewCounties.getItems().addAll(response.getResponse().get(i).getTitle());
            }
        });
```

## Информация по JavaFX-demo

* Приложение, которое запрашивает у VK информацию о странах

VK предоставляет определенный функционал для разработчиков, данный функционал называется API.

Каждая функция в API - это HTTP-запрос. То есть отправив такой запрос, мы можем получить определенные данные.

Для того, чтобы отправить http-запрос с нашего JavaFX приложения, мы подключили библиотеку spring-web. Класс RestTemplate описанный там, позволяет отправлять различные HTTP-запросы и получать ответы.

Данные от VK приходят в формате JSON (читайте в вики). Эти данные необходимо преобразовать в Java-объекты с целью дальнейшего использования.

Для этого мы подключили библиотеки jackson (pom.xml)
