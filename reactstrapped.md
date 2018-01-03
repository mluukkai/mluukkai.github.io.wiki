```js
import React from 'react'
import {
  BrowserRouter as Router,
  Route, Link, Redirect
} from 'react-router-dom'

import { Container, Table, 
  Collapse, Alert,
  Navbar,
  NavbarToggler,
  NavbarBrand,
  Nav,
  NavItem,
  NavLink,
  Button, Form, FormGroup, Label, Input, FormText 
} from 'reactstrap'

const Home = () => (
  <div>
    <h2>TKTL notes app</h2>

    Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
  </div>
)

const Note = ({note}) => {
  return(
  <div>
    <h2>{note.content}</h2>
    <div>{note.user}</div>
    <div><strong>{note.important? 'tärkeä' : ''}</strong></div>
  </div>
)}

const Notes = ({notes}) => (
  <div>
    <h2>Notes</h2>
    <Table striped>
      <tbody>
        {notes.map(note=>
          <tr key={note.id}>
            <td>
              <Link to={`/notes/${note.id}`}>{note.content}</Link>
            </td>
            <td>
              {note.user}
            </td>
          </tr>
        )}
      </tbody>
    </Table>
  </div>
)

const Users = ({notes}) => (
  <div>
    <h2>TKTL notes app</h2>
    <ul>
      <li>Matti Luukkainen</li>
      <li>Juha Tauriainen</li>
      <li>Arto Hellas</li>
    </ul>  
  </div>
)

const Login = ({onLogin, history}) => {
  const onSubmit = (e) => {
    e.preventDefault()
    onLogin(e.target.username.value)
    history.push('/')
  }
  return (
  <div>
    <h2>login</h2>
    <Form onSubmit={onSubmit}>
      <FormGroup>
        <Label>username</Label> 
        <Input name='username'/>
      </FormGroup>
      <FormGroup>
        <Label>password</Label> 
        <Input type='password'/>
      </FormGroup>     
      <Button>login</Button>
    </Form>
  </div>
)}

class App extends React.Component {
  constructor() {
    super()
    this.state = {
      isOpen: false,
      notes: [
        {
          id: 1,
          content: 'HTML on helppoa',
          important: true,
          user: 'Matti Luukkainen'
        },
        {
          id: 2,
          content: 'Selain pystyy suorittamaan vain javascriptiä',
          important: false,
          user: 'Matti Luukkainen'
        },
        {
          id: 3,
          content: 'HTTP-protokollan tärkeimmät metodit ovat GET ja POST',
          important: true,
          user: 'Arto Hellas'
        }
      ],
      user: null,
      message: null
    }
  }
  
  toggle = () => {
    this.setState({
      isOpen: !this.state.isOpen
    })
  }

  login = (user) => {
    this.setState({user, message: `welcome ${user}`})
    setTimeout(() => {
      this.setState({message: null})
    }, 10000);
  }

  render() {
    const noteById = (id) =>
      this.state.notes.find(note => note.id === Number(id)) 

    const style = {
      color: 'green',
      fontStyle: 'italic',
      fontSize: 16
    }

    return (
      <Container>     
        <Router>
          <div>
            <Navbar color="transpafetn" light expand="md">
              <NavbarBrand href="/">note app</NavbarBrand>
              <NavbarToggler onClick={this.toggle} />
              <Collapse isOpen={this.state.isOpen} navbar>
                <Nav className="ml-auto" navbar>
                  <NavItem>
                    <NavLink tag={Link} to="/somewhere" />
                  </NavItem>
                  <NavItem>
                    <NavLink>
                      <Link to="/">home</Link>
                    </NavLink>
                  </NavItem>                
                  <NavItem>
                    <NavLink>
                      <Link to="/notes">notes</Link>
                    </NavLink>
                  </NavItem>
                  <NavItem>
                    <NavLink>
                      <Link to="/users">users</Link>
                    </NavLink>          
                  </NavItem>
                  <NavItem>
                    <NavLink>
                      {this.state.user
                        ? <em>{this.state.user} logged in</em>
                        : <Link to="/login">login</Link>
                      }
                    </NavLink>
                  </NavItem>                  
                </Nav>
              </Collapse>
            </Navbar>

            {(this.state.message && 
              <Alert color="success">
                {this.state.message}
              </Alert>
            )}   

            <Route exact path="/" render={() => <Home />} />
            <Route exact path="/notes" render={() => <Notes notes={this.state.notes}/>} />
            <Route exact path="/notes/:id" render={({match}) => 
              <Note note={noteById(match.params.id)} />}
            />            
            <Route path="/users" render={() => 
              this.state.user 
                ? <Users />
                : <Redirect to="/login" />
              }/>
            <Route path="/login" render={({history}) => 
              <Login history={history} onLogin={this.login}/>} 
            />
          </div>
        </Router>
        <div style={style}>
          <br />
          <em>Note app, Department of Computer Science 2018</em>
        </div>  
      </Container>
    )
  }
}

export default App
```