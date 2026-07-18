<template>
    <div id="main">
        <nav>
            <h1>Toolbox</h1>
        </nav>
        <div id="content">
            <slot></slot>
        </div>
    </div>
</template>

<style>

body {
    margin: 0;
}

#main {
    background: #DDDEDD;
    min-width: 100vw;
    min-height: 100vh;
    font-family: 'Michroma';
}

nav {
    position: sticky;
    top: 0;
    left: 0;
    width: 100%;
    height: 32px;
    background: #EEEEEE;
    border-bottom: 1px solid #BBB;

    display: inline-flex;
    justify-content: flex-start;
    align-items: center;
}

nav h1 {
    font-size: 12px;
    font-weight: bold;
    padding: 0 16px;
    text-transform: uppercase;
}

#main #content {
    position: relative;
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
    contain: layout;
}

</style>