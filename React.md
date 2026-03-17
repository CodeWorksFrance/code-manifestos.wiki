# React Code Manifesto

## Avoid using ternaries in JSX

**Counter example**:

```jsx
function ProgressBar() {
  return <Bar ... />
}

function Toolbar() {
  const [saving, setSaving] = useState(false);

  return <div>{saving && <ProgressBar />}</div>;
}
```

**Suggested alternative**:

```tsx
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
  const [saving, setSaving] = useState(false);

  return (
    <div>
        <ProgressBar saving={saving} />
    </div>
  );
}
```

Rationale : ternaries are hard to read.

Also, the principle here is 'the components knows if it should display itself',
which is not far from the Single Responsibility Principle :)

## Group related props together

Imagine you have a form with several tabs, and you have a component
for the buttons at the bottom.

In the from footer, you have 3 buttons: 'previous', 'next', 'submit'

**Counter example**:

```tsx
function Form() {
  const { onSubmit } = useProcessForm();

  const { handleTabClick, handleNextTab, handlePreviousTab } = /.../;

  // The form has some required fields in a least one of the tabs,
  // so it's never valid and the submit button must be disabled
  const [isValid, setIsValid] = useState(false);

  return (
    <form>
    <Tabs handleTabClick={handleTabClick} />

    <FormFooter
      handleNextTab={handleNextTab}>
      handlePreviousTab={handlePreviousTab}
      onSubmit={onSubmit}
      isValid={isValid}
    />

  </form>
  );
}


type FormFooterProps = {
  handleTabClick: (tabIndex: number) => void;
  handlePreviousTab: () => void;
  handleNextTab: () => void;
  onSubmit: () => void;
  isValid: boolean
}

function FormFooter(props: FormFooterProps ) {
  const {handleTabClick, handlePreviousTab, handleNextTab, onSubmit, isValid} = props;

  <NextButton handleNext={handleNextTab} />
  <PreviousButton handlePrevious={handlePreviousTab} />

  <SubmitButton disabled={!isValid} onClick={onSubmit}>
}
```

**Suggested alternative**: group props using meaningful names,
by separating props relative to from handling from the ones
related to tab navigation:

```tsx
type TabNavigationProps = {
  handleTabClick: (tabIndex: number) => void;
  handlePreviousTab: () => void;
  handleNextTab: () => void;
}

type FormProps = {
   onSubmit: () => void;
  isValid: boolean
}

type FormFooterProps = {
  tabNavigation: TabNavigationProps,
  from: FormProps,
}

function FormFooter(props: FormFooterProps ) {
  const {tabNavigation, form} = props;

  const {handleNextTab, handlePreviousTab}  = tabNavigation;
  <NextButton handleNext={handleNextTab} />
  <PreviousButton handlePrevious={handlePreviousTab} />

  const {isValue, onSubmit} = form;
  <SubmitButton disabled={!isValid} onClick={onSubmit}>
}
```

And the top component now becomes:

```tsx
function Form() {
  const { onSubmit } = useProcessForm();
  const [isValid, setIsValid] = useState(false);
  const form = { onSubmit, isValid };

  const tabNavigation = /.../;


  return (
    <form>
    <Tabs navigation={tabNavigation} />

    <FormFooter
      navigation={tabNavigation}
      form={form}
    />

  </form>
```

This will greatly helps future refactorings :)
