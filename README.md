# Site-para-Isabelle
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Uma coisa que eu queria te contar</title>

<style>
:root {
    --pink: #e99ab5;
    --deep: #9e526f;
    --pale: #fff5f8;
    --ink: #493b42;
}

* {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
    background: var(--pale);
    color: var(--ink);
    font-family: Georgia, "Times New Roman", serif;
}

button {
    font: inherit;
}

.screen {
    min-height: 100vh;
    padding: 34px 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
}

.wrap {
    width: min(100%, 760px);
    margin: auto;
    text-align: center;
    position: relative;
    z-index: 2;
}

.eyebrow {
    font: 12px Arial, sans-serif;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--deep);
}

h1 {
    font-size: clamp(38px, 9vw, 66px);
    font-weight: normal;
    line-height: 1.08;
    margin: 18px 0;
}

h2 {
    font-size: clamp(29px, 7vw, 43px);
    font-weight: normal;
    margin: 12px 0 22px;
}

p {
    font-size: clamp(17px, 4vw, 20px);
    line-height: 1.85;
}

.lead {
    max-width: 590px;
    margin: 0 auto 28px;
}

.btn {
    border: 0;
    border-radius: 999px;
    background: var(--deep);
    color: white;
    padding: 15px 27px;
    cursor: pointer;
    box-shadow: 0 8px 24px #9e526f2b;
    transition: .2s;
}

.btn:hover {
    transform: translateY(-2px);
}

.btn.secondary {
    background: white;
    color: var(--deep);
    border: 1px solid #edc5d3;
}

.card {
    background: #ffffffd9;
    border: 1px solid #f1d9e2;
    border-radius: 24px;
    padding: 26px;
    box-shadow: 0 18px 50px #8c536015;
    margin: 18px auto;
    text-align: left;
}

.card p {
    margin: 8px 0;
}

.timeline {
    display: grid;
    gap: 14px;
    text-align: left;
    max-width: 620px;
    margin: 28px auto;
}

.event {
    border-left: 2px solid var(--pink);
    padding: 2px 0 8px 20px;
}

.date {
    font: 12px Arial, sans-serif;
    letter-spacing: 2px;
    color: var(--deep);
    text-transform: uppercase;
}

.event p {
    margin: 6px 0;
    font-size: 17px;
}

.tag {
    display: inline-block;
    border: 1px solid #efcbd7;
    border-radius: 99px;
    padding: 8px 13px;
    margin: 5px;
    font: 13px Arial, sans-serif;
    color: var(--deep);
    background: #fff;
}

.envelope {
    width: 210px;
    height: 140px;
    margin: 32px auto 22px;
    position: relative;
    background: #f2c5d4;
    border-radius: 8px;
    cursor: pointer;
    box-shadow: 0 12px 30px #9e526f24;
}

.envelope:before {
    content: "";
    position: absolute;
    inset: 0;
    background: #f7dce5;
    clip-path: polygon(0 0,50% 58%,100% 0);
    transform-origin: top;
    transition: transform .8s;
    z-index: 3;
}

.envelope:after {
    content: "";
    position: absolute;
    inset: 0;
    background: #e9a9bf;
    clip-path: polygon(0 100%,50% 48%,100% 100%);
    z-index: 2;
}

.envelope.open:before {
    transform: rotateX(180deg);
}

.seal {
    position: absolute;
    z-index: 
