`Game game;
	game.Init(hInstance);
	std::cout << "hello";
	DeltaTime dt;
	float deltaTime = 0.0f;
	float deltaNega = 0;



	while (game.isRunning())
	{

		deltaTime = dt.getDeltaTimeInSeconds();
		if (deltaTime > 1.0f)
			deltaTime = 1 / 60.0f;

		//This is to avoid Pollevents from fucking with the game
		deltaTime = deltaTime - deltaNega;
		game.Clear();

		//Pollevents
		Timer::StartTimer();
		game.PollEvents();
		Timer::StopTimer();
		deltaNega = Timer::GetDurationInSeconds();
		//Draw and update
		game.ImGuiFrameStart();
		game.Update(deltaTime);
		game.Draw();
	}

	DX::g_shaderManager.Release();
	return 0;
`