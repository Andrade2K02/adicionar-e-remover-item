# adicionar-e-remover-item
adiciona e remove item
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exercicio</title>
</head>
<body>
    <h2>Lista Dinâmica</h1>
    <input type="text" id="novoItem" placeholder="Digite algo">
    <button onclick="adicionarItem()">Adicionar</button>
    <button onclick="removerUltimo()">Remover último</button>
    <ul id="Lista"></ul>
    <script src="script.js"></script>
</body>
</html>

function adicionarItem(){
    let itens = document.querySelectorAll("#lista li")
    
    itens.forEach(function(item){
        item.addEventListener("mouseover",function(){
            this.style.background = "lightyellow"
        })
        item.addEventListener("mouseout", function(){
            this.style.background = ""
        })
    })

    let valor = document.getElementById("novoItem").value
    
    if (valor.trim()!==""){
    let li = document.createElement("li")

        li.innerText = valor

        document.getElementById("Lista").appendChild(li)

        document.getElementById("novoItem").value = ""
    }
    else {
        alert("Digite algum valor antes de adicionar")
    }
}



function removerUltimo(){
    let lista = document.getElementById("Lista")
    if (lista.lastChild){
        lista.removeChild(lista.lastChild)
    }
}
