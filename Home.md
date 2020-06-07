Welcome to the robot-api-nodejs wiki!

## Los componentes y DB 

### var express = require("express");//hola
### var ROBOTS_COLLECTION = "robots";
### var MARTEROBOTS_COLLECTION = "marterobots";
### var LUNAROBOTS_COLLECTION = "lunarobots";
### var COMANDOSROBOTS_COLLECTION = "comandosrobots";
### var ROBOTHISTORY_COLLECTION = "robothistory";
### var ROBOTS_USUARIO = "usuarios";
### var ROBOTS_TICKET_SALE_PRODSERV = "robots_ticket_prodserv";


//to use the api get/post for POS sale store
### var POS_PAIS = "storesales_coountry";
### var POS_TIENDA = "storesales_coontrystore";
### var POS_USUARIO = "storesales_users";

### var POS_PRODSERV = "storesales_coontryprodserv";

//to use the api get/post for POS loyalty points /sale store

### var PAY_ISSUER_LOYALTYCARD = "loyal_IssuerBank_LoyaltyCard";


## Lista de API services :


/*  "/api/robots"
 *    GET: finds all robots
 *    POST: creates a new robot
 */

app.get("/api/robots", function(req, res) {

app.get("/api/robots01", function(req, res) {
 
app.post("/api/robots", function(req, res) {

/*  "/api/robots/:id"
 *    GET: find robot by id
 *    PUT: update robot by id
 *    DELETE: deletes robot by id
 */

app.get("/api/robots/:name", function(req, res) {

app.put("/api/robots/:id", function(req, res) {

app.delete("/api/robots/:id", function(req, res) {

app.get("/api/robotscambialonlat/:nombre/:lat/:lon", function(req, res) {

//-----------------------------------------------COMANDOSROBOTS_COLLECTION
/*  "/api/comandosrobots"
 *    GET: finds all comandosrobots
 *    POST: creates a new comandorobot
 */

app.get("/api/comandosrobots", function(req, res) {

app.get("/api/comandosrobotspendientes/:nombrerobot", function(req, res) {

app.get("/api/comandosrobots01", function(req, res) {

  var query = { nombrerobot: "balderillas" };

app.post("/api/comandosrobots", function(req, res) {

/*  "/api/comnadosrobots/:id"
 *    GET: find comandosrobots by id
 *    PUT: update comandosrobots by id
 *    DELETE: deletes comandosrobots by id
 */

app.get("/api/comandosrobots/:id", function(req, res) {

app.put("/api/comandosrobots/:id", function(req, res) {

app.get("/api/comandosrobotscambiaestatus/:id/:nombrerobot/:seq/:comando/:tiempo/:status", function(req, res) {

app.post("/api/comandosrobotscambiaestatus02/", function(req, res) {

app.delete("/api/comandosrobots/:id", function(req, res) {


//-----------------------------------------------ROBOTHISTORY_COLLECTION
/*  "/api/robothistory"
 *    GET: finds all robothistory
 *    POST: creates a new robothistory
 */

app.get("/api/robothistory", function(req, res) {

app.get("/api/robothistorypendientes/:nombre", function(req, res) {

app.post("/api/robothistory", function(req, res) {

/*  "/api/robothistory/:id"
 *    GET: find robothistory by id
 *    PUT: update robothistory by id
 *    DELETE: deletes robothistory by id
 */

app.get("/api/robothistory/:id", function(req, res) {

app.put("/api/robothistory/:id", function(req, res) {

app.get("/api/robothistorycambiaposicion/:id/:nombre/:tipo/:comandoprevio/:lat/:lon/:ano/:mes/:dia/:hora/:minuto/:segundo", function(req, res) {

app.post("/api/robothistorycambiaposicion02/", function(req, res) {

app.delete("/api/robothistory/:id", function(req, res) {



//------------------------------------------USARIOS
/*  "/api/urobots_traetodos"
 *    GET: finds all usuarios
 *    POST: creates a new usuarios
 */

app.get("/api/urobots_traetodos", function(req, res) {

//------------------------------------------ USUARIOS robots
/*  "/api/urobots_quiensoy/:id"
 
 *    GET: find quiensoy by id
 *    PUT: update quiensoy by id
 *    DELETE: deletes quiensoy by id
 */

app.get("/api/urobots_quiensoy/:id", function(req, res) {



//-----------------------------------------------POS COOUNTRY
/*  "/api/pos_country"
 *    GET: finds all pos_country
 *    POST: creates a new pos_country
 */

app.get("/api/pos_country", function(req, res) {

//------------------------------------------POS COOUNTRY STORE
/*  "/api/pos_countrystore"
 *    GET: finds all pos_countrystore
 *    POST: creates a new pos_countrystore
 */

app.get("/api/pos_countrystore", function(req, res) {

//------------------------------------------POS USARIOS
/*  "/api/pos_traetodos"
 *    GET: finds all pos_usuarios
 *    POST: creates a new pos_usuarios
 */

app.get("/api/pos_traetodos", function(req, res) {

//------------------------------------------POS USARIOS
/*  "/api/pos_quiensoy/:id"
 
 *    GET: find quiensoy by id
 *    PUT: update quiensoy by id
 *    DELETE: deletes quiensoy by id
 */

app.get("/api/pos_quiensoy/:id", function(req, res) {

//------------------------------------------POS PRODSERV
/*  "/api/pos_prodservtodos"
 *    GET: finds all pos_prodserv
 *    POST: creates a new pos_proserv
 */

app.get("/api/pos_prodservtodos", function(req, res) {

app.get("/api/pos_prodservtipo/:eltipo", function(req, res) {


//-----------------------------ROBOT TICKET -Sale 
// PRODSERV   sale of robots and services
/*  "/api/robot_prodservtodos"
 *    GET: finds all pos_prodserv
 *    POST: creates a new pos_proserv
 */

app.get("/api/robot_prodservtodos", function(req, res) {

app.get("/api/robot_prodservtipo/:eltipo", function(req, res) {



/*  "/api/marterobots"
 *    GET: finds all robots in marte
 *    POST: creates a new robot in marte
 */

app.get("/api/marterobots", function(req, res) {

app.get("/api/marterobots01", function(req, res) {


 
app.post("/api/marterobots", function(req, res) {

/*  "/api/marterobots/:id"
 *    GET: find robot by id
 *    PUT: update robot by id
 *    DELETE: deletes robot by id
 */

app.get("/api/marterobots/:name", function(req, res) {

app.put("/api/marterobots/:id", function(req, res) {

app.delete("/api/marterobots/:id", function(req, res) {

app.get("/api/marterobotscambialonlat/:nombre/:lat/:lon", function(req, res) {


//////////////////////////luna


/*  "/api/linarobots"
 *    GET: finds all robots in luna
 *    POST: creates a new robot un luna
 */

app.get("/api/lunarobots", function(req, res) {

app.get("/api/lunarobots01", function(req, res) {


 
app.post("/api/lunarobots", function(req, res) {


/*  "/api/lunarobots/:id"
 *    GET: find robot by id
 *    PUT: update robot by id
 *    DELETE: deletes robot by id
 */

app.get("/api/lunarobots/:name", function(req, res) {

app.put("/api/lunarobots/:id", function(req, res) {


app.delete("/api/lunarobots/:id", function(req, res) {

app.get("/api/lunarobotscambialonlat/:nombre/:lat/:lon", function(req, res) {



//////////////////////////payment modules: 
///////////////////COUNTER/ACQ/PAYSCHEMA/ISSSUER


/*  "/api/pau_loyaltycard"
 *    GET: finds all loyalty carda 
 *    POST: creates a loyalty card
*/

app.get("/api/pay_loyaltycard", function(req, res) {

app.get("/api/pay_loyaltycard01", function(req, res) {


 //available:{ $subtract: [ available, req.params.monto]    }


app.get("/api/pay_card_authorizepayment/:cuenta/:expyear/:expmonth/:monto/:reference", function(req, res) {

app.get("/api/pay_card_authorizedeposit/:cuenta/:expyear/:expmonth/:monto/:reference", function(req, res) {
 
app.get("/api/pay_card_authorizewithdrawal/:cuenta/:expyear/:expmonth/:monto/:reference", function(req, res) {

// Generic check the amount available in the account.
function handleCurrentBalance(res, reason, message, cuenta, monto,code) {


// Generic update  amount available in the account.
function handleSetNewAmount(res, reason, message, cuenta, monto,code) {


app.post("/api/pay_card_withdrawal", function(req, res) {
