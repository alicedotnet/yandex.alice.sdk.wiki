# Начало работы

В целом вам нужно будет создать контроллер с POST методом действия, принимающим объект класса AliceRequest в качестве параметра.

Метод может вернуть один из 3-х типов ответов в соответствии с [протоколом алисы](https://yandex.ru/dev/dialogs/alice/doc/protocol-docpage/#response):
* AliceResponse - без изображений
* AliceImageResponse - с одним изображением
* AliceGalleryResponse - с галереей из нескольких изображений

Простой пример реализации описанной выше функциональности:

```c#
using Microsoft.AspNetCore.Mvc;
using Yandex.Alice.Sdk.Models;

[ApiController]
[Route("[controller]")]
public class AliceController : ControllerBase
{
    [HttpPost]
    [Route("/alice")]
    public IActionResult Get(AliceRequest aliceRequest)
    {
        return Ok(new AliceResponse(aliceRequest, "Привет"));
    }
}
```