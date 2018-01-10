FinesSE may be integrated into a FitNesse instance as an extension. FinesSE fixtures are invoked with fitSharp that needs to be installed. 

## Setup steps
### 1. Place FinesSE release into a separate folder
### 2. Setup fitSharp runner (if not already)
!define TEST_SYSTEM {slim}  
!define COMMAND_PATTERN {%m -r fitSharp.Slim.Service.Runner %p}  
!define TEST_RUNNER {_(fitSharp folder)_\Runner.exe}  
### 3. Import FinesSE.Bootstrapper  
!|import|  
|FinesSE.Bootstrapper|  
### 4. Add all FinesSE libraries to classpath
!path _(FinesSE folder)_\\*.dll 
### 5. Set up default web driver
Download and place a chosen web driver into a FinesSE folder

Use a FinesSE configuration file to set this web driver as default 
### 6. Write tests with FinesSE
!| script                 |SE                                    |  
|open                     |http://www.github.com                 |  
|windowMaximize                                                  |  
|close|