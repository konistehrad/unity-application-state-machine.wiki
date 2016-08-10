Welcome to the unity-application-state-machine wiki!


I'm thinking something like this


		`TransitionResponse TransitionToState(int targetStateId, TransitionPriority priority = TransitionPriority.Default){`
		`///make sure we are pointing to a valid state`
		`if(targetStateId <0 || targetStateId >= states.Length){`
			`return TransitionResponse.Failure;`
		`}`

		`ApplicationState targetState = states[targetStateId];`
		`ApplicationState currentState = states[currentStateId];`

		`/// we should not permit re-entry on application states, since they are globally scoped`
		`/// we could specifically permit this is the specif state allows it as a 'reset'`
		`if(targetState == currentState){`
			`return TransitionResponse.Failure;`
		`}`

		`if(waitingForTransition){`
			`return TransitionResponse.Failure;`
		`}`

		
		`bool canExit = currentState.SignalExit(targetState);`
		`bool canEnter = targetState.SignalEnter(currentState);`
		`if(!canExit || !canEnter){`
			`currentState.CancelExit(targetState);`
			`targetState.CancelEnter(targetState);`
			`return TransitionResponse.Failure;`
		`}`

		`if(currentState.Mode == Mode.ReadyForExit && targetState.Mode == Mode.ReadyForEntry){`
			`currentState.Exit();`
			`targetState.Enter();`
			`currentStateId = targetStateId;`
			`waitingForTransition = false;`
			`return TransitionResponse.Success;`
		`}`
		`else{waitingForTransition = false;`
			`currentTransitionTargetId = targetStateId;`
			`waitingForTransition = true;`
			`return TransitionResponse.InProgress;`
		`}`


	`}`