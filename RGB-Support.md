This list is based on Logitech's documentation.

## Keyboards supporting per-key RGB
- G915 TKL/G913 TKL
- G815/G813
- G915/G913
- PRO X
- PRO
- G513 Carbon/Silver
- G512 Carbon
- G213 Prodigy
- G910 Orion Spark/Orion Spectrum v2
- G810 Orion Spectrum
- G213 (supports zones too)
- G410 Atlas Spectrum

## Peripherals supporting zoned RGB
### Keyboards

- G213

  _This mapping also works for keyboards supporting per-key RGB._

  | ID | Name |
  |----|------|
  | 0 | Entire Keyboard |
  | 1 | Left Side |
  | 2 | Center |
  | 3 | Right Side |
  | 4 | Arrow keys side |
  | 5 | Numpad keys side |

### Mice
- G900 Chaos Spectrum/G903

  | ID | Name |
  |----|------|
  | 0 | DPI indicator |
  | 1 | Logo |

- G303 Daedalus Apex

  | ID | Name |
  |----|------|
  | 0 | Sides |
  | 1 | Logo |

- G403/G703

  | ID | Name |
  |----|------|
  | 0 | Scroll wheel |
  | 1 | Logo |

- PRO Gaming Mouse

  | ID | Name |
  |----|------|
  | 0 | Logo and sides |

- Powerplay

  | ID | Name |
  |----|------|
  | 0 | Logo |

### Headsets and Speakers
- G633/G933

  | ID | Name |
  |----|------|
  | 0 | Logo (on both left & right side) |
  | 1 | Back side (the stripe on both left & right side) |

- G560 Lightsync

  | ID | Name |
  |----|------|
  | 0 | Front left zone |
  | 1 | Front right zone |
  | 2 | Rear left zone |
  | 3 | Rear right zone |

## Peripherals supporting full RGB
Full RGB is when a peripheral has only one zone (e.g. for keyboards the zone covers the entire keyboard).
### Keyboards
All per-key and zoned RGB keyboards support full RGB too.
- G510/G510s
- G110 (ignores Green)
- G19/G19s
- G13

### Mice
- G300 (only supports red on/off, green on/off, blue on/off, or a combination of the three)
- G600

## Peripherals supporting monochrome lighting
On these the highest value for R, G and B define the brightness (ex. `R=0, G=50, B=75` will result in the lighting brightness being 75%, since B > R and G, and B is 75)
### Keyboards
#### Per-key
- G610 Orion Brown & Orion Red
#### Full
- G105/G105 Call of Duty
#### 3 levels of brightness
- G11
- G15 v2
- G15 v1

The level of brightness of these keyboards is determined by the color value (the highest of R, G and B as stated above):

  | Color value | Level |
  |----|------|
  | < 33 | Off |
  | 33-66 | Low |
  | > 66 | High |