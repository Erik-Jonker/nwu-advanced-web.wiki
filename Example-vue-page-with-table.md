### Create an html file and paste this

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Bookings</title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.3/umd/popper.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js"></script>
    <script src="https://unpkg.com/vue"></script>


</head>
<body>
<div id="app">
<nav class="navbar navbar-expand-sm bg-dark navbar-dark">
    <div class="collapse navbar-collapse" id="collapsibleNavbar">
        <ul class="navbar-nav">
            <li class="nav-item">
                <a class="nav-link" href="#">Menu Item 1</a>
            </li>
            <li class="nav-item">
                <a class="nav-link" href="#">Menu Item 2</a>
            </li>
            <li class="nav-item">
                <a class="nav-link" href="#">Menu Item 3</a>
            </li>
        </ul>
        <ul class="navbar-nav ml-auto">
            <li class="nav-item">
                <a class="nav-link">Right Menu item 1</a>
            </li>
        </ul>

    </div>
</nav>

<div class="jumbotron text-left" style="margin-bottom:0">
    <h1>Page Name</h1>
</div>

<div class="container">
    <div class="table-responsive">
        <table class="table table-hover">
            <thead>
            <tr>
                <th v-for="header in tableHeaders">{{header}}</th>
            </tr>
            </thead>
            <tbody>
            <tr v-for="cell in tableCells">
                <td>{{cell.name}}</td>
                <td>{{cell.surname}}</td>
                <td>{{cell.email}}</td>
                <td>{{cell.birthday}}</td>
                <td>{{cell.service}}</td>
                <td>{{cell.status}}</td>
                <td>
                    <div class="btn-group">
                        <button type="button" class="btn btn-primary" @click="setStatus(cell.bookingid, 'approve')">Approve</button>
                        <button type="button" class="btn btn-primary" @click="setStatus(cell.bookingid, 'deny')">Deny</button>
                        <button type="button" class="btn btn-primary" @click="setStatus(cell.bookingid, 'finish')">Finish</button>
                    </div>
                </td>
            </tr>
            </tbody>
        </table>
    </div>
</div>
</div>
<script>
    new Vue({
        el: '#app',
        data: {
            tableHeaders:[
                'Firstname',
                'Lastname',
                'Email',
                'Birthday',
                'Service',
                'Status',
            ],
            tableCells:[
                {userid:'1', bookingid: 4, name: 'John', surname:'Smith',email:'john@example.com',service:'Color',birthday:'1994-08-18',status:'Approved'},
                {userid:'2', bookingid: 7, name:'Jakes', surname:'Snakes',email:'jake@example.com',service:'Hair cut',birthday:'1995-06-17',status:'Denied'},
            ]
        },
        methods:{
            setStatus(bookingid, status)
            {
                console.log('Setting booking #' + bookingid + ' to status ' + status);
            }
        }
    })
</script>
</body>
</html>
```
