# Generic Worker

The Generic Worker is a fundamental component in NErlNet, providing a flexible and extensible framework for implementing custom machine learning logic. It is designed as a state machine with a set of hooks (controller functions) that allow developers to inject their own code at various stages of the worker's lifecycle. This makes it possible to implement a wide range of distributed learning algorithms without modifying the core NErlNet framework.

## Controller Hooks

The controller hooks are functions that you can implement to customize the behavior of a worker. These hooks are called at specific points in the worker's state transitions.

### `Init`
-   **Description**: Called when the worker is first initialized.
-   **Use Case**: Perform one-time setup tasks, such as initializing model parameters or setting up data structures.

### `Pre-Idle` and `Post-Idle`
-   **Description**: Called just before and after the worker enters the `Idle` state.
-   **Use Case**: `Pre-Idle` can be used for cleanup after a training or prediction phase. `Post-Idle` can be used to prepare the worker for the next phase.

### `Pre-Train` and `Post-Train`
-   **Description**: Called before and after the worker performs a training step.
-   **Use Case**: `Pre-Train` is ideal for preparing data or model parameters for training. `Post-Train` is where you would typically implement logic for model updates, such as aggregating gradients in a federated learning scenario.

### `Pre-Predict` and `Post-Predict`
-   **Description**: Called before and after the worker performs a prediction.
-   **Use Case**: `Pre-Predict` can be used to prepare the input data. `Post-Predict` can be used to process the prediction results.

## Source Stream Handlers

These handlers manage the flow of data from a `Source` to a worker.

### `Start Stream`
-   **Description**: Called when a new data stream is initiated from a source.
-   **Use Case**: Prepare the worker to receive data, for example, by resetting batch counters.

### `End Stream`
-   **Description**: Called when the data stream from a source has ended.
-   **Use Case**: Perform any finalization tasks related to the data stream.

## Worker-to-Worker Communication

The Generic Worker provides a set of functions for communication between workers, which is essential for many distributed algorithms.

### `Send Message`
-   **Description**: Sends a message to another worker.
-   **Use Case**: Direct communication between workers, for example, to exchange model parameters.

### `Send Message With Event`
-   **Description**: Sends a message that triggers a specific event on the receiving worker.
-   **Use Case**: To synchronize actions between workers.

### `Add Message to Inbox Queue`
-   **Description**: Adds a message to the worker's own message queue.
-   **Use Case**: For deferred processing of a message.

### `Get All Messages`
-   **Description**: Retrieves all messages from the worker's inbox.
-   **Use Case**: To process a batch of messages at once.

## Specific Worker Implementations

The Generic Worker serves as a base for creating more specialized workers.

### Federated Client
-   **Description**: An implementation of a client in a federated learning setup. It uses the `Post-Train` hook to send its model updates to a federated server.

### Federated Server
-   **Description**: An implementation of a parameter server in a federated learning setup. It receives model updates from federated clients, aggregates them, and sends the updated model back to the clients. This is typically handled within a custom message handler.

