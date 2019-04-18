# MJM Tax Services

### About
MJM Tax Services is a web application built for Dr. Matthew J. Mize, who files taxes for his clients. This application addresses invited user registration and login, secure file uploads, and administration management of the uploaded files.

### Installation
To install, clone the master branch into a folder on a web server. All links are relative, so there is no need to change anything except for the database information located in the /inc/conn.php file.

### Requirements
The following are the supported installations for this project. Older versions may work, but are unofficial.
* PHP 7.2
* MySQL 5.7
* Apache2 2.4.29

### Use
Users can only register if they use a valid registration link, which can be generated on the invite.html page.
As of 18 April 2019, registered users may log in to the system, but there is no functionality. Additionally, anyone has access to the page that generates registration links, but this will not be the case in the future.


### MIT License

Copyright (c) 2019 Marcus Hershberger & Tyler Snodderly

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.