<!DOCTYPE html>
<html lang="en">
<head>
//右侧箭头
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0">
    <title>Title</title>

    <style>
        html body{
            margin: 0;
            padding: 0;
        }
        .demobg{
            position: relative;
            background-color: green;
            height: 100px;
            text-align: center;
        }
        .demobg::after{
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

<div class="demobg">
<div style="line-height: 100px">sssssssssssssssssssewwwwwwwwwwwwwwwwwwaaaaaaaa</div>
</div>



</body>
</html>