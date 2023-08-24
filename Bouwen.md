Ik ga 3 zero states bouwen.

Dit ga ik doen met html en css.

Ik heb ervoor gekozen om te bouwen met behulp van sections. Dit heb ik zo gedaan zodat ik deze makkelijk kon verwisselen in mijn verschillende soorten versies.

## Sections

De twee sections die ik heb gebruikt waren.

```html 

<section class="campspace_widget__image">
     
   <img src="https://campspace.com/media/detail/uploads/space/38/17/fc/3817fca8c428f244070c63336d4013f0.jpg" />
             
</section>
```

Dit is voor de afbeelding.

en de section voor de informatie 

```html

<section class="campspace_widget__info">
              <img
                class="campspace_widget__info_logo" src="https://www.duurzaam-ondernemen.nl/wordpress/wp-content/uploads/2021/08/campspace.png" alt="campspace logo"
              />
              <span class="campspace_widget__info_title"
                > ⚡️ Book Right away!
                </span
              >
             
                <a
                  href="https://campspace.com/en/s/terug-naar-de-basis-natuurkampeerterrein-in-dranouter-heuvelland_5038?pitchTypeId=2846&"
                >
                  <div class="campspace_widget__info_button">Book now</div>
                </a>
              </div>
            </section>

```

Met een display: grid heb ik de sections en plek gegeven en een bepaalde hoogte en lengte. 

```css

.campspace_widget {
  display: grid;
  grid-template-columns: 40% 40%;
  grid-template-rows: 1fr;
  grid-column-gap: 120px;
  grid-row-gap: 0px;

  width: 900px;
  height: 375px;
  background-color: white;

  border-radius: 25px;

  position: absolute;
  left: 28%;
  top: 28%;
}
```
