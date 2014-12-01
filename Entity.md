Entity module provides two mechanisms: state machine and message passing. Here is a simplified class diagram of the module:

![Diagram](http://i.imgur.com/Jn9P5Hf.png)

A subclass of the `BaseEntity` represents an object that can be registered at the `EntityManager` and, as such, use the message dispatch mechanism. It also inherits an interface for updating its state in the game loop. The last thing is that it can aggregate a number of state machines that can be used for its logic management.

The typical use scenario is to subclass `BaseEntity`. This is how it could look like:

    class CharacterEntity : public BaseEntity, public NonCopyable {
        private:
        public:
            enum Message {
                WalkRight, WalkLeft, Jump, Crouch
            };
            CharacterEntity(int id) : BaseEntity(id) {//set initial state for movementSM }
            bool handleMessage(const Message &msg) {movementSM->onMessage(this, msg); //...}
            void update() {movementSM->onUpdate(this); //...}
            StateMachine<PlayerEntity>* movementSM; //There can be any number of agregated state machines.
    };

Now we have to define some states for the `movementSM`. Also make sure that `movementSM` is assigned some initial state. A state could be defined like this:

    class IdleState : public State< CharacterEntity > {
        void onEnter(CharacterEntity *entity) { //change animation to idle}
        void onUpdate(CharacterEntity *entity) { //update animation with respect to passing time}
        void onExit(CharacterEntity *entity) {}
        bool onMessage(CharacterEntity * entity, const Message &msg) { //change movementSM state to either WalkRightState, WalkLeftState or JumpState}
    };

Then somewhere we create an instance of our entity (preferably using a factory method):

    std::unique_ptr<CharacterEntity> ent([](){
        CharacterEntity* ent = new CharacterEntity(-1) //-1 means auto-assign id
        Entity::EntityManager::getInstance().registerEntity(ent);
        Return ent;
    }())

Now our game only has to repeatedly call `update()` on our entity. The entity state can be affected either by direct method calls on the entity or its state machine or using message passing. A message could look something like this:

    Entity::MessageDispatcher::registerMessage(id-of-sender, id-of-receiver, CharacterEntity::Message::WalkRight, send-delay-time, additional-data);

It will be delivered to the entity after `send-delay-time` passes.