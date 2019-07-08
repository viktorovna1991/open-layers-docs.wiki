<h3>Получение текущих координат при клике на карту </h3>
<pre>
 this.map.on('singleclick', (evt): any => {
      const coordinate = toLonLat(evt.coordinate);
      content.innerHTML =
        `<p>Текущие координаты:</p>
        <code> ${coordinate} </code>`;
      overlay.setPosition(coordinate);
    });
</pre>