<!DOCTYPE html>
<html lang="en">
<head>
//通用左右箭头垂直居中
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0">
    <title>Title</title>

    <style>
        html body{
            margin: 0;
            padding: 0;
        }
        .comm_right{
            position: relative;
            background-color: green;
            height: 100px;
            text-align: center;
        }
        .comm_right::before{
            content: '';
            position: absolute;
            width: 2rem;
            height: 100%;
            display: block;
            top: 0;
            left: 1rem;
            margin: auto 0;
            background: url("../images/head_back.png") center no-repeat;
            background-size: 2rem;
        }
        .comm_right::after{
            content: '';
            position: absolute;
            width: 2rem;
            height: 100%;
            display: block;
            top: 0;
            right: 1rem;
            margin: auto 0;
            background: url("../images/comm_right_icon.png") center no-repeat;
            background-size: 2rem;
        }

    </style>

</head>
<body>

<div class="comm_right">
<div style="line-height: 100px">ssssssewwwwwwwwwwwwwwwwwwaaaaaaaa</div>
</div>

</body>
</html>