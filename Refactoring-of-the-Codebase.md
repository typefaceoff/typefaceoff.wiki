# Refactoring for Qualilty Software

## Inline functions
Refactors were made in App.tsx, ProofFullWidthLine.tsx, ProofHalfWidthLine.tsx

Specifically inline event handlers for button elements were extracted into their own functions. 
These included setCommonText(), handlePrint(), updateProofingText()

Inline styles were also extracted to its separate function, such as 

```typescript
const paragraphStyle: React.CSSProperties = {
    fontSize: pointSize,
    lineHeight: lineHeight,
    maxHeight: 100 * lineHeight,
  };
```

Refactoring the inline functions into their own entity is a beneficial for writing clean and maintainable code. Meaningful function names were used to make the code more self-explanatory for developers. By extracting the button logic, it can be reused across multiple buttons, which helps avoid the code smell - duplicate code. As software evolves, if you need to modify the event handler, you can do it in one place, sampling maintenance and makes debugging easier during tests. Overall this refactor leads to a reduction in code smells and technical debt, resulting in higher software quality.	

## Constants file
Another refactor was the creation of the constants file 

It was discovered that the proofing text:

```typescript
const proofingText = `There was nothing very remarkable in that …`;
```

 was declared as a constant in two files App.tsx and FontTextPlaceholders.tsx.

To avoid duplicate code, it was decided to create a constants file at ‘constants/index.js.’ that will allow for constants to be imported and used in component files

```typescript
export const proofingText = `There was nothing so very remarkable in that …`;
```

It was also found in the file ProofHalfWidthLine.tsx that there was a hardcoded constant:

```typescript
maxHeight: 100 * lineHeight,
```

To avoid hardcoded values, and to organise the code so that constants can be more easily found in case they need to be changed, the hardcoded constant was added to index.js and the use was updated where the hardcoded value was originally found.

Benefits include prevention of the code smell - hard-coded lengthy values that are spread across multiple files. Instead, developers can import these constants whenever needed and be rest assured that the value is consistent. It also reduces technical debt and promotes good coding practices, as values are organised in one location, making it easier to manage updates and changes to the codebase.

## Merging functions
Two functions setAliceText() and setProofText() serves two different buttons, which replaces all the text fields in FontPreview. These two functions share similar code, so we decided to merge them into one function and have the replacement text be passed to the function when the corresponding it clicked.
```typescript
  // Event handler to set a common text for all proof elements
  const setCommonText = () => {
    const all = document.getElementsByClassName('proof');
    for (const elem of all) {
      elem.textContent = proofingText;
    }
  };
```

## File structure
To make it easier to find needed files, new folders were created to hold line formatting tsx files and proofing template tsx files.

## Template file merging
Previously created Article.tsx and FontPreview.tsx were very similar files, with duplicated code. Duplicated code should be reduced as much as possible as it makes the code base easier to expand and reduces the storage space taken up by the code. A new file was created, Template.tsx, which merged the two files. The only difference between the two files was the return statement inside of const Template. The following code was put in its place:
```typescript
  if (template == 'Article') {
    return (
      <section>
        <style>{fontFace}</style>
        <div style={fontStyles}>
          <ArticleTextPlaceholders lineHeight={lineHeight} />
        </div>
      </section>
    );
  } else if (template == 'Poster') {
    return (
      <section>
        <style>{fontFace}</style>
        <div style={fontStyles}>
          <PosterTextPlaceholders lineHeight={lineHeight} />
        </div>
      </section>
    );
  } else if (template == 'Template') {
    return (
      <section>
        <style>{fontFace}</style>
        <div style={fontStyles}>
          <FontTextPlaceholders lineHeight={lineHeight} />
        </div>
      </section>
    );
  } else {
    return <></>;
  }
```
This used a newly added variable to facilitate the change, "template", which the options of being either 'Article', 'Poster' or 'Template'.
Changes were made in App.tsx to facilitate this change as well, where the old files were originally used.

## Moving code into index.css

It was found that the same code (CSS variables) was used in style sheets `ProofCenteredLine.css`, `ProofFullWidthLine.css` & `ProofHalfWidthLine.css`

This code was moved up into `index.css` where any stylesheet can then access the CSS variable (`--color-hover-highlight`) without need of duplicate code

<img width="1111" alt="Screenshot 2023-10-22 at 14 18 06" src="https://github.com/typefaceoff/typefaceoff/assets/100731419/52f1d0a8-c6dd-4610-8978-695bd873b6a5">


