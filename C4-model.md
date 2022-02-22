The C4 model is created using the tool: https://structurizr.com/

C1 - General view
![structurizr-72464-Weatherplatform-SystemContext](https://user-images.githubusercontent.com/9386381/155231282-5ffad932-1919-44b8-8599-b1547d3e977c.png)

	workspace {
    model {
        user = person "User" {
            description "User with or without an account"
        }
 
 		softwareSystem = softwareSystem "Weather platform" {
            webapp = container "Web Application" {
                user -> this "Uses"
            }
            container "Database" {
                webapp -> this "Reads from and writes to"
            }
        }
        
        softwareSystemm = softwareSystem "Weather API" {
                webapp2 = container "Web Application" {
                this -> softwareSystem "Gets weather information"
            }
        }
        
        
    }

    views {
        systemContext softwareSystem {
            include *
            autolayout lr
        }

        container softwareSystem {
            include *
            autolayout lr
        }
        

        theme default
    }
	}