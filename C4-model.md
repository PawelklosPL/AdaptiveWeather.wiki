The C4 model is created using the tool: https://structurizr.com/

C1 - General view
![C1](https://user-images.githubusercontent.com/9386381/155422679-dd3f706a-7efd-47ea-8df3-8c8410a08611.png)

C2 - System view
![C2](https://user-images.githubusercontent.com/9386381/155422738-0a07e483-7a09-47dc-b368-ce94e5e9428d.png)

C3 - Component view
![C3](https://user-images.githubusercontent.com/9386381/155861648-5219824e-bc16-46ab-8d2d-47f4f391b8c3.png)


     workspace {    
        model {
            user = person "User" {
                description "User with or without an account"
            }
     
             softwareSystem = softwareSystem "Weather platform" {
                desktopApp = container "Desktop application" {
                    user -> this "Uses"
                }
                mobileApp = container "Mobile app" {
                    user -> this "Uses"
                }
                ApiControler = container "Api - Controler" {
                    InterfaceToDonwloadWeather = component "Interface to donwload weather" "1234" {
                        this -> desktopApp "Uses [json/https]"
                        this -> mobileApp "Uses [json/https]"
                    }
                    webapp3 = component "Reset Password" {
                        this -> desktopApp "Uses [json/https]"
                        this -> mobileApp "Uses [json/https]"
                    }
                    logIn = component "LogIn" {
                        this -> desktopApp "Uses [json/https]"
                        this -> mobileApp "Uses [json/https]"
                    }
                    CreateAcc = component "Create account" {
                        this -> desktopApp "Uses [json/https]"
                        this -> mobileApp "Uses [json/https]"
                    }
                    securyty = component "Security bridge" {
                        this -> webapp3 "Uses [json/https]"
                        this -> logIn "Uses [json/https]"
                        this -> CreateAcc "Uses [json/https]"
                    }
                      DBinterfaceApi = component "Database interface" {
                        this -> securyty "Get data about user"
                    }
                    
                    weatherReasoning = component "Weather inference based on your user profile" {
                        InterfaceToDonwloadWeather -> this "downloads and sends data from the weather profile"
                        
                        DBinterfaceApi -> this "Uses [json/https]"
                    }
                    
                  
                    
                    desktopApp -> this "Reads from and writes to"
                    mobileApp -> this "Reads from and writes to"
                }
                dataBase = container "Database" {
                    this -> DBinterfaceApi "read/write"
                    ApiControler -> this "Read/Write"
                }
            }
            
            softwareSystemm = softwareSystem "Weather API" {
                    webapp2 = container "Web Application" {
                    ApiControler -> this "Api Call"
                    weatherReasoning -> this "Uses [json/https]"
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
            
            component ApiControler {
                include *
                autolayout lr
            }
    
            theme default
        }
    
    }
