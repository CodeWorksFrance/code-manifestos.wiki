# React Code Manifesto


## Avoid using ternaries in JSX

Counter example:

```jsx
function ProgressBar() {
  return <Bar ... />
}

function Toolbar() {
  const saving = false;

  return <div>{saving && <ProgressBar />}</div>;
}
``` 

Suggested alternative:

```
function ProgressBar(props) {
  const  {saving} = props;
  if(!saving) {
    return null;
  }

  return (
    <Bar ... />
  )
}

function Toolbar() {
  const saving = false;

  return (
    <div>
        <ProgressBar saving={saving} />
    </div>
  );
}
```



        


