# App.js

Note :- First Install the boiler Plate 

In the `App.js` file, you would typically define your main application component, which may include a combination of UI components and logic. Here's how you can write the `App.js` file using Upkaran.js:

```javascript
import { createState, render } from './Upkaran.js';

// Create reactive state
const initialState = {
    count: 0
};
const state = createState(initialState);

// Define the main application component
export function App() {
    // Define a component to render the count
    const Counter = () => {
        return {
            type: 'div',
            content: `Count: ${state.getState().count}`,
            onclick: () => {
                state.setState({ count: state.getState().count + 1 });
            }
        };
    };

    // Return the main application component
    return {
        type: 'div',
        content: [
            {
                type: 'h1',
                content: 'Upkaran.js Counter'
            },
            Counter() // Render the Counter component
        ]
    };
}
