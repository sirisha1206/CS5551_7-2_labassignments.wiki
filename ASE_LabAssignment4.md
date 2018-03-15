## Welcome to ASE Lab Assignment 4 WIKI page!!!

Name: Naga Sirisha Sunkara

ClassId: 40

Technical Partner Name: Vinay Santhosham

Technical Partner ClassId: 32

LabId : 7-2

Professor: Yugi Lee

# Task

The objective of this assignment is to create an ionic mashup application with two webservices.

## 1) The following screenshot is Login Page for the ionic application

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7322.PNG)

## 2) The following screenshot is Login Page with error message when wrong credentials entered.

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7323.PNG)

## 3) The following screenshot is Login Page with success message when correct credentials entered.

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7327.PNG)

## 4) Code Snippet for login page implementation.

`var LoginPage = (function () {
    function LoginPage(navCtrl, navParams, alertCtrl) {
        this.navCtrl = navCtrl;
        this.navParams = navParams;
        this.alertCtrl = alertCtrl;
    }
    LoginPage.prototype.ionViewDidLoad = function () {
        console.log('ionViewDidLoad LoginPage');
    };
    LoginPage.prototype.signInUser = function () {
        var localuname = localStorage.getItem('username');
        var localpwd = localStorage.getItem('password');
        if (this.user.value == localuname && this.password.value == localpwd) {
            this.navCtrl.push(__WEBPACK_IMPORTED_MODULE_2__main_main__["a" /* MainPage */]);
        }
        else {
            var alert_1 = this.alertCtrl.create({
                title: 'Login unsuccessful!',
                subTitle: 'Username or Password incorrect!!',
        console.log(this.user.value, this.password.value);`_['OK']            })

## 5) The following screenshot displays Register Page

![](https://github.com/sirisha1206/CS5551_7-2_labassignments/blob/master/Lab4/Documentation/IMG_7324.PNG)


## 6) 
