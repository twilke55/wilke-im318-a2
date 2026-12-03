<hr>
<script>
    let todoItem = $state('');
    let todoList = $state([]);

    function addItem(event){
        //prevent form destroying page
        event.preventDefault();

        //if statement to prevent null objects from being added to the list
        if(todoItem != ""){

        //add items to list
        todoList = [...todoList, {
            text: todoItem,
            done: false
        }];
    }
        //document.createElement('hr');

        //clear item from list
        todoItem = '';

    }
    $inspect(todoList); 

    //remove any item
    function removeItem(index){
        todoList.splice(index,1);
    }

    //remove done items
    function removeDone(){
        todoList = todoList.filter(item => !item.done);
        
    }

    //remove all items
    function removeAll(){
        todoList = "";
    }
    
</script>

<form onsubmit={addItem}>
    <input type="text" name="todo-item" id="todo-item" bind:value={todoItem}>
    <button type="submit">Add Item</button>
    
</form>

<hr>

<div class="todo-list">
    <ul>
        {#each todoList as item, index}
            <li>
                <input type="checkbox" bind:checked={item.done}>
                <span class:done={item.done}>{item.text}</span>
                <button type="button" onclick={() => removeItem(index)}>x</button>
                <hr>
            </li>
        {/each}
    </ul>
    
    
</div>
<button type="button" onclick={()=> removeDone()}>Clear done items</button>
<button type="button" onclick={()=> removeAll()}>Clear all items</button>
<hr>

<style>
    .done{
        color:rgb(174, 174, 174);
        text-decoration: line-through;
    }
</style>
