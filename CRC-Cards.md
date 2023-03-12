<!-- Old CRC cards -->
<!-- ![CRC_page-0001](https://user-images.githubusercontent.com/75195979/218577021-6a09fde5-bcd6-447a-a748-c0390739fe9d.jpg) -->
<!-- ![CRC_page-0002](https://user-images.githubusercontent.com/75195979/218577028-ed55ce40-9fb1-42da-bf51-921ac7c02dc8.jpg) -->
<!-- ![CRC_page-0003](https://user-images.githubusercontent.com/75195979/218577031-d852371f-d663-4afb-ac8c-7dff8889da9f.jpg) -->

# Views

## MainActivity
| **Responsibilities** | **Collaborators** |
|---|---|
| To be extended by other classes | SecondActivity |
|  | LoginActivity |
|  | AppCompatActivity |

## LoginActivity
| **Responsibilities** | **Collaborators** |
|---|---|
| Displays login form | MainActivity |
| Logs users in | Database |
| Registers new users | Player |

## MapsActivity
| **Responsibilities** | **Collaborators** |
|---|---|
| Displays a map with all the QR codes | MainActivity |
|  | Database |

## PokemonAddActivity
| **Responsibilities** | **Collaborators** |
|---|---|
| Prompts user to save photo of QR code | MainActivity |
| Prompts user to save geolocation of QR code | QrScannerActivity |
| Prompts user to capture QR code | Database |
| Prompts user to release QR code |  |

## QrScannerActivity
| **Responsibilities** | **Collaborators** |
|---|---|
| Scans QR code | MainActivity |
|  | PokemonAddActivity |

## ProfilePageFragment
| **Responsibilities** | **Collaborators** |
|---|---|
| Displays the user's profile | MainActivity |
|  | Player |
|  | Database |

## OverviewFragment
| **Responsibilities** | **Collaborators** |
|---|---|
| Displays an overview of the user | MainActivity |
| Displays list of QR codes | Player |
|  | Database |
|  | Pokemon |
|  | PokemonArrayAdapter |

# Models

## Database
| **Responsibilities** | **Collaborators** |
|---|---|
| Stores information of players | PokemonAddActivity |
| Stores information of QR codes | MapsActivity |
|  | LoginActivity |
|  | Player |
|  | Pokemon |

## Player
| **Responsibilities** | **Collaborators** |
|---|---|
| Represents a player | LoginActivity |
| Collects QR codes | ProfilePageFragment |
| Assigns a unique ID for the user | OverviewFragment |
|  | Pokemon |
|  | Database |

## Pokemon
| **Responsibilities** | **Collaborators** |
|---|---|
| Represent a QR code | Player |
| To be collected | Database |
| Hash QR codes | PokemonAddActivity |
|  | OverviewFragment |

# Controllers

## PokemonArrayAdapter
| **Responsibilities** | **Collaborators** |
|---|---|
| Pass QR code data to OverviewFragment | OverviewFragment |
|  | Pokemon |